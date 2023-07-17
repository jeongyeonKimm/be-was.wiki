# HTTP(HyperText Transfer Protocol)

텍스트 기반의 통신 규약으로 인터넷에서 데이터를 주고받을 수 있는 프로토콜

### HTTP 동작

클라이언트가 브라우저를 통해 어떤 서비스를 url을 통하거나 다른 것을 통해서 요청(request) 하면 서버에서는 해당 요청 사항에 맞는 결과를 찾아서 사용자에게 응답(response)

- request: client → server
- response: server → client

HTML 뿐만 아니라 Plain text로 부터 JSON 데이터 및 XML과 같은 형태의 정보도 주고 받을 수 있고, 보통을 클라이언트가 정보를 어떤 형태로 받고 싶은지 명시해주는 경우가 많음

### HTTP 특징

- HTTP 메시지는 HTTP 서버와 HTTP 클라이언트에 의해 해석됨
- TCP/IP를 이용하는 응용 프로토콜(컴퓨터와 컴퓨터 간에 데이터를 전송할 수 있도록 하는 장치로 인터넷이라는 거대한 통신망을 통해 데이터를 주고 받는 기능을 이용하는 응용 프로토콜)
- HTTP는 연결 상태를 유지하지 않는 비연결성 프로토콜(이러한 단점 해결을 위해 Cookie와 Session 등장)
- HTTP는 연결을 유지하지 않는 프로토콜이기 때문에 요청/응답 방식으로 동작

![스크린샷 2023-07-14 오전 11.03.16.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fe1f9506-472f-412c-9ef9-61d548e416fa/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.03.16.png)

### Request(요청)

- 클라이언트 → 서버
- 종류
    - `GET`: 자료를 요청할 때
    - `POST`: 자료의 생성을 요청할 때
    - `PUT`: 자료의 수정을 요청할 때
    - `DELETE`: 자료의 삭제를 요청할 때
- 구조
    
    ![스크린샷 2023-07-14 오전 11.20.14.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ffda8d80-28c8-4bc4-b5c0-080ca392ccf4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.20.14.png)
    
    - `start line(시작줄)`
        - HTTP Method
        - Request target
        - HTTP version
    - `headers(헤더)`
        - 요청에 대한 정보
        - Host: 요청하는 호스트에 대한 호스트명 및 포트번호
        - User-Agent: 클라이언트 소프트웨어(브라우저, OS) 명칭 및 버전 정보
        - From: 클라이언트 사용자 메일 주소
        - Cookie: 서버에 의해 Set-Cookie로 클라이언트에게 설정된 쿠키 정보
        - Referer: 바로 직전에 머물렀던 웹 링크 주소
        - If-Modified-Since: 제시한 일시 이후로만 변경된 리소스를 취득 요청
        - Authorization: 인증 토큰(JWT/Bearer Token)을 서버로 보낼 때 사용, “토큰의 종류 + 실제 토큰 문자”
        - Origin: 서버로 POST 요청을 보낼 때, 요청이 어느 주소에서 시작되었는지 나타냄 / 여기서 요청을 보낸 주소와 받는 주소가 다르면 CORS 에러 발생 / 응답 헤더의 Access-Control-Allow-Origin과 관련
        - Accept: 클라이언트 자신이 원하는 미디어 타입 및 우선순위를 알림(ex. Accept: */*, Accept: image/*)
        - Accept-Charset: 클라이언트 자신이 원하는 문자 집합
        - Accept-Encoding: 클라이언트 자신이 원하는 문자 인코딩 방식
        - Accept-Language: 클라이언트 자신이 원하는 가능한 언어
        
        ![스크린샷 2023-07-14 오전 11.40.32.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/274b43a3-3a1f-459d-a659-8d1ae8bf0da0/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.40.32.png)
        
        ![스크린샷 2023-07-14 오전 11.26.52.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5539e2a0-3aba-4400-a07f-8712de8644a9/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.26.52.png)
        
    - `body(본문)`
        - 헤더와 한 줄 간격(Blank line)이 있음
- Content-Type 헤더 종류
    - applicatoin/x-www-form-urlencoded
        - form 데이터 내용을 메시지 바디 통해 전송(key=value, 쿼리 파라미터 형식)
        - 전송 데이터를 url encode 처리
    - multipart/form-data
        - 바이너리 데이터(파일 업로드)
        - 다른 종류의 여러 파일과 form 데이터 함께 전송 가능
    - application-json
        - TEXT, XML, JSON

### Response(응답)

- 서버 → 클라이언트
- `Status Code(상태 코드)`
    - 1XX (조건부 응답): 요청을 받았으며 작업 계속
    - 2XX (성공): 클라이언트가 요청한 동작을 수신하여 이해했고 승낙했으며 성공적으로 처리함
    - 3XX (리다이렉션 완료): 클라이언트는 요청을 마치기 위해 추가 동작을 취해야 함
    - 4XX (요청 오류): 클라이언트에 오류가 있음
    - 5XX (서버 오류): 서버가 유효한 요청을 명백하게 수행하지 못함
- 구조
    
    ![스크린샷 2023-07-14 오전 11.46.33.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cb19b59a-ef93-420f-aeec-f35f0e87c40a/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.46.33.png)
    
    - `status line`
        - HTTP version
        - Statuc code
        - Status text
    - `headers`
        - Request Header와 동일하지만 response에서만 사용되는 값들이 있음
        - Date: HTTP 메시지를 생성한 일시
        - Server: 요청을 처리하는 origin 서버의 소프트웨어 정보
        - Location: 페이지 리다이렉션 / Location이 있으면 Location 위치로 자동 이동 / 상태코드 3XX에서 사용됨
        - Allow: 서버 측에서 지원 가능한 HTTP 메서드 리스트
        - Retry-After: Uer Agent가 다음 요청을 하기까지 기다려야 하는 시간
        - Set-Cookie: 서버에서 클라이언트로 쿠키 전달
        
        ![스크린샷 2023-07-14 오전 11.51.37.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5e806297-4049-48e9-ace2-219a332d8c61/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.51.37.png)
        
    - `body`
        - 요청한 데이터를 담음

### 버전별 HTTP

- HTTP/0.9
    - GET 메서드만 지원
    - HTTP 헤더 X
    - HTML 파일 전송만 가능
- HTTP/1.0
    - connection 하나 당 요청-응답 하나
    - Content-Type 지원으로 HTML 이외의 문서 전송 가능
    - 브라우저 요청 성공, 실패 파악 가능
- HTTP/1.1
    - keep-alive, 파이프라이닝, 청크 전송, 캐시 제어 ⇒ 성능 개선
    - Head Of Line Blockin(HOL): 앞 요청이 길어지면 뒤 요청은 blocking 됨
    - 연속된 요청에 헤더의 많은 부분 중복
- HTTP/2
    - HTTP 메시지 전송 방식 전환
        - (기존) 일반 텍스트 → (개선) Binary Framing 계층을 추가해서 보내는 메시지를 프레임(frame)이라는 단위로 분할하며 추가적으로 바이너리로 인코딩
        - 바이너리 형식으로 파싱 속도, 전송 속도 빨라지고, 오류 발생 가능성 낮아짐
    - Multiplexed Stream
        - 스트림으로 요청-응답 교환, 하나의 커넥션에 여러개의 스트림 존재 가능
        - 프레임이 각 요청의 스트림을 통해 전달되며, 하나의 커넥션 안에 여러개의 스트림 존재 가능해 다중화(multiplexing) 가능
        - 동시에 여러 요청 처리가 가능
        - 스트림을 통해 응답의 순서가 의미가 없어지면서 HOL Blocking 해결
    - Stream Prioritization
        - 스트림 간의 우선 순위 부여
    - Server Push
    - Header Compression
        - 요청과 응답의 헤더 메타데이터를 압축해 오버헤드 감소
    - 여전히 TCP 고유의 HOL Blocking이 남아 있음
- QUIC | HTTP/3
    - QUIC
        - Google에서 개발한 UDP 기반 전송 프로토콜
        - TCP 3-way handshake 과정 최적화에 초점
        - 스트림 당 독립된 Stream chain을 구성하여 TCP HOL Blocking 해결
    - HTTP/3
        - QUIC 기반 버전

### 메소드

- `GET`
    - 리소스 조회
    - 서버에 query(query parameter, query string)를 통해 데이터 전달
    - 메시지 바디를 통해서도 데이터 전달이 가능하지만 지원하지 않는 서버가 있어 권장 X
    - 캐싱(caching) 가능
- `POST`
    - 전달한 데이터 처리/생성 요청
    - 메시지 바디를 통해 서버로 요청 데이터 전달
    - 주로 신규 리소스 등록, 프로세스 처리에 사용
    - JSON 조회 데이터를 넘겨야 하는데 GET이 애매한 경우
    - 멱등 X
- `PUT`
    - 리소스를 대체
        - 리소스가 있으면 대체(완전히 대체)
        - 리소스가 없으면 생성
    - 클라이언트가 리소스 식별
        - 클라이언트가 리소스 위치를 알고 URI 지정
- `PATCH`
    - 리소스 부분 변경
- `DELETE`
    - 리소스 제거
- HEAD
    - GET과 동일하지만 서버에서 body return X
    - 리소스를 받지 않고 오직 찾기만 원할 때 사용
    - 서버의 응답 헤더를 통해 수정 여부 확인
- TRACE
    - 클라이언트의 요청 패킷이 방화벽, Proxy 서버, Gateway 등을 거치면서 패킷의 변조가 일어날 수 있는데, 이 때 서버에 도달 했을 때의 최종 패킷의 요청 패킷 내용을 응답 받을 수 있음
    - 요청 했던 패킷과 응답 받은 패킷의 내용 비교하며 변조 유무 확인
    - 요청의 최종 수신자는 반드시 송신자에게 200 OK 응답 내용으로 수신한 메시지 반송
    - 최초 클라이언트의 요청에는 body X
- OPTION
    - 예비 요청 (Preflight): 본 요청 전 안전한지 확인
    - 서버의 지원 가능한 HTTP 메서드와 출처를 응답 받아 CORS 정책 검ㅅ

![스크린샷 2023-07-17 오후 11.01.07.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bbf691f5-4590-44df-be5e-fe69980fcf2a/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-07-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.01.07.png)