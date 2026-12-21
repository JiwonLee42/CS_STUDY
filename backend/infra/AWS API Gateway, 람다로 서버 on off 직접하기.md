---
date: 2026-09-22
---
### AWS API Gateway란..?


### 전체 플로우

- 로그인한다. 
	- Api gateway -> auth-github lambda -> github 조직 멤버 확인 -> 멤버면 dynamoDB에 로그인 기록, 토큰 발급
- 서버를 끄거나 켤 때
	- API gateway ->  authorizer 함수로 토큰 검증 -> stop lambda , 모니터링은 무음으로, EC2 중지 -> dynamoDB에 stop으로 기록
- 이력 조회
	- Api gateway -> authorizer 함수로 검증 -> history lambda -> dynamoDB에서 pk='AUDIT' 를 최신순 20건만 조회하고, 화면에서 표로 표시

### Github 로그인  + DynamoDB 연결

백오피스 -> API GateWay -> 람다 ( AWS 로 연결 ) + (Github 로그인 연결)

백오피스는 프론트만 구현했고, github 로그인 인증이 된 사용자만 가능하다. 
github에서 해당 프로젝트의 조직 멤버 또는 Admin 권한 이상을 가지고 있는지 확인하고, 확인되면 로그인이 되는 구조다. 
그리고 해당 사용자가 켜기,끄기를 했는지에 대한 정보가 저장되어야 한다. 
그러려면 DynamoDB라는걸 활용해야 한다. 

즉 로그인 검증 -> Github에 맞기고, authorizer는 서명,만료만을 확인하고 Stateless한 방식으로 해서, 세션같은것을 따로 저장하지 않는다. 
Lambda authorizer 라는걸 사용해서 할것이다.  이건 Github 로그인을 할 때 사용한 토큰을 검증하는 함수다. 요청마다 토큰의 서명,만료만 확인하는 식으로 한다. 


```
POST /stop  (Authorization: Bearer <JWT>)
  → API Gateway가 authorizer Lambda를 먼저 호출
  → authorizer: SSM에서 키를 읽고 → JWT 검증
       ├ 실패 → { isAuthorized: false } → API Gateway가 401로 끊음 (stop 함수는 실행조차 안 됨)
       └ 성공 → { isAuthorized: true, context: { user: "jiwon" } }
  → stop Lambda 실행: 요청 context에서 user를 꺼내 EC2 중지
```


### DynamoDB란?

- AWS가 관리해 주는 서버리스 테이터베이스다. 사용한 만큼 과금되는 방식이다.
- 키로 찾는 방식으로, SQL의 JOIN처럼 복잡한 조회는 못한다. 
- 즉 인스턴스와는 별개로 존재한다. 그렇지만 또 RDB를 쓰기에는 복잡한 구조가 필요가 없다.  Redis 같이 Key-value 구조를 쓰기에는 Dev 서버는 인스턴스 안에 redis를 컨테이너를 띄워놓는 구조이고, ElastiCache는 비용이 비싸다. 그리고 서브넷,보안그룹으로 설정해줘야 한다. VPC 안에서 접근 가능하도록 해야 한다는 것이다. 그런데 문제가, Lambda는 Github API를 호출해야 하기 때문에 인터넷이 되는 환경이어야 한다. 즉 !! 이 이력 관리는 별도 존재해야 하는 것이라서 IAM 권한만으로 해야 한다는 것이다. 그리고 Redis 자체가 애플리케이션과 연관되어있는 '메모리 캐시' 기 때문에, 서버 외부에 존재해야 하는 느낌의 DEV 서버 전원 OFF,ON 설정 기록을 저장하기에는 부적합하다고 볼 수가 있다. 
- CloudWatch logs의 경우도 기록이 남긴 하지만, 화면에 이력을 보여주기에는 DynamoDB가 편하다고 볼 수 있다. 

| pk      | sk                          | user     | action         | result  | detail         | ttl        |
| ------- | --------------------------- | -------- | -------------- | ------- | -------------- | ---------- |
| `AUDIT` | `2026-09-22T09:03:11Z#a1b2` | jiwon    | `LOGIN`        | SUCCESS |                | 1794000000 |
| `AUDIT` | `2026-09-22T09:03:40Z#c3d4` | jiwon    | `STOP`         | SUCCESS |                | 1794000000 |
| `AUDIT` | `2026-09-22T09:10:02Z#e5f6` | stranger | `LOGIN_DENIED` | FAILURE | not org member | 1794000000 |

### Terraform으로 생성해보기

**`infra/envs/ops/`** (Terraform, 기존 dev/prod와 같은 규칙)

- `versions.tf`: `linku` 프로파일과 계정 ID 고정, 공통 태그
- `lambda.tf`: Lambda 4개(authorizer, status, start, stop)와 로그 그룹(30일 보관)
- `iam.tf`: 함수별 역할. start/stop은 **dev 인스턴스 ARN 하나에만** 권한이 있어서 prod는 건드릴 수 없어요.
- `api.tf`: API Gateway(HTTP API), CORS, authorizer, 호출량 제한(초당 5회)
- `ssm.tf`: JWT 서명 키 자리(값은 `CHANGE_ME`, 실제 값은 CLI로 넣어요)
- `README.md`: 배포·테스트 절차

**`infra/lambda/`** (Node 22, 의존성 없음)

- `authorizer`: 토큰 서명·알고리즘·발급자·만료를 확인해요. 검증 로직은 `verify.mjs`로 분리해서 테스트할 수 있게 했어요.
- `status`, `start`, `stop`: 프론트 `ServerStatus` 계약에 맞춘 응답, 이미 그 상태면 `409`
- `mint-token.mjs`: 로그인 Lambda가 생기기 전에 API를 시험할 토큰 발급기

#### `status` / `start` / `stop`

- **status**: `DescribeInstances`로 EC2 상태를 조회하고, 켜져 있을 때만 `DEV_HEALTH_URL`을 3초 제한으로 호출해서 앱이 살아있는지 본다. 응답 모양은 백오피스의 `ServerStatus`와 일치시킨다.
- **start / stop**: 먼저 현재 상태를 확인해요. start는 `stopped`일 때만, stop은 `running`일 때만 진행하고, 아니면 **409**를 돌려줘요. `user`는 요청 본문이 아니라 **authorizer가 검증한 값**(`event.requestContext.authorizer.lambda.user`)에서 가져와서 다른 사람 이름을 사칭할 수 없고, 실행 결과는 JSON 로그로 CloudWatch에 남는다. 

변수는 tfvars에 넣어서 관리하는 식으로.. ? 근데 jwt 서명 키만 가지고 있는 거니깐, 그냥 테라폼이 키 직접 생성하는 방식으로 했다. 
```tfvars
resource "random_password" "jwt_key" {
  length  = 64
  special = false
}

resource "aws_ssm_parameter" "jwt_key" {
  name  = var.jwt_key_parameter_name
  type  = "SecureString"
  value = random_password.jwt_key.result
}
```

토큰 검증 로직

```js
import { createHmac, timingSafeEqual } from 'node:crypto'

/** 세션 토큰 발급자. 2단계의 로그인 Lambda 도 같은 값으로 발급 */
export const ISSUER = 'linku-ops'

function decodeJson(part) {
  return JSON.parse(Buffer.from(part, 'base64url').toString('utf8'))
}

/**
 * HS256 JWT 를 검증하고 claims 를 돌려주고, 유효하지 않으면 null
 * 서명, 알고리즘(HS256만 허용), 발급자, sub, 만료를 모두 확인
 */
export function verifyToken(token, key, now = Date.now()) {
  if (!key || typeof token !== 'string') return null

  const parts = token.split('.')
  if (parts.length !== 3) return null
  const [header, payload, signature] = parts
  
  try {
	// 헤더의 알고리즘 확인
    if (decodeJson(header).alg !== 'HS256') return null

    const expected = createHmac('sha256', key).update(`${header}.${payload}`).digest()
    const given = Buffer.from(signature, 'base64url')
    if (given.length !== expected.length || !timingSafeEqual(given, expected)) return null
	// payload 확인하고 검증 통과하면 claims 반환
    const claims = decodeJson(payload)
    if (claims.iss !== ISSUER) return null
    if (typeof claims.sub !== 'string' || claims.sub === '') return null
    if (typeof claims.exp !== 'number' || claims.exp * 1000 <= now) return null
    return claims
  } catch {
    return null
  }
}

```

authorizer/index.mjs
```js
import { GetParameterCommand, SSMClient } from '@aws-sdk/client-ssm'
import { verifyToken } from './verify.mjs'

const ssm = new SSMClient({})
const PLACEHOLDER = 'CHANGE_ME'

// 서명 키는 컨테이너가 살아 있는 동안 캐시한다. (키를 바꾸면 컨테이너가 교체될 때까지 이전 키가 남을 수 있다)
let keyPromise

function loadKey() {
  keyPromise ??= ssm
    .send(new GetParameterCommand({ Name: process.env.JWT_KEY_PARAM, WithDecryption: true }))
    .then((res) => res.Parameter?.Value ?? '')
    .catch((error) => {
      keyPromise = undefined
      throw error
    })
  return keyPromise
}

const deny = { isAuthorized: false }

// API Gateway HTTP API 의 Lambda authorizer (payload 2.0, simple response)
export async function handler(event) {
  try {
    const key = await loadKey()
    if (!key || key === PLACEHOLDER) {
      // 아직 실제 키를 넣지 않은 상태. 키를 넣은 직후 바로 반영되도록 캐시하지 않는다.
      keyPromise = undefined
      return deny
    }

    const header = event.headers?.authorization ?? ''
    const token = header.startsWith('Bearer ') ? header.slice('Bearer '.length) : ''
    const claims = verifyToken(token, key)
    if (!claims) return deny

    return { isAuthorized: true, context: { user: claims.sub } }
  } catch (error) {
    console.error('authorizer error', error)
    return deny
  }
}

```