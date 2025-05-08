<img width="928" alt="image" src="https://github.com/user-attachments/assets/1ca1252d-8614-4991-bacc-76a082af75a5" />

<img width="935" alt="image" src="https://github.com/user-attachments/assets/e7163353-8b87-4ee2-b24a-050b780de5a9" />

<img width="927" alt="image" src="https://github.com/user-attachments/assets/5b19c875-8925-4bf6-a87a-66f863214d2c" />  

HTTP 헤더는 클라이언트와 서버가 요청 또는 응답으로 부가적인 정보를 전송할 수 있게 해줍니다.  
HTTP 요청을 할 때, 일반헤더, 요청헤더, 응답헤더가 자동적으로 생성됩니다.  

<img width="927" alt="image" src="https://github.com/user-attachments/assets/b101e6a6-f292-4740-9a81-2b845c810f45" />  

이처럼 3가지 헤더가 생성이 됩니다. ​  
이 중에서 요청, 응답 헤더에 대해 설명하겠습니다.   

<img width="929" alt="image" src="https://github.com/user-attachments/assets/6f789355-1eb2-4b37-9c37-cd5f4fdf24dd" />   

요청 헤더에는 먼저 Host. 서버의 도메인 네임이며 반드시 하나가 존재해야합니다.​  
그 다음 User-Agent는 가장 흔하게 보고 사용하는 헤더인데요. 현재 사용자가 어떤 클라이언트를 통해 요청을 보냈는지 알 수 있습니다. 이를 활용해 사용기기 통계를 내기도 한다고 합니다.​   
Accept는 클라이언트가 허용할 수 있는 파일 형식입니다.​   
그 외에도 Cookie정보, Origin 등이 있습니다.​   

<img width="932" alt="image" src="https://github.com/user-attachments/assets/d60cfdc4-1852-4710-a551-a280c8f58109" />

응답헤더는 응답과 함께 전송되는 메타데이터입니다.​  
Server는 웹 서버 정보를 나타내고, Date는 응답 메세지가 생성된 시간이며, Cache-Control은 캐시 관리에 대한 정보입니다.​   
그 외에도 응답하는 내용의 타입과 문자 포맷을 출력해주고, 서버에서 사용자에게 세션 쿠키 정보를 전달해줍니다.​   

<img width="931" alt="image" src="https://github.com/user-attachments/assets/ef18b08c-aa22-47b6-8058-5596f17c8a10" />  

이어서 HTTP 메서드에 대해 알아보겠습니다.​   
크롬 주소창에 작성하면 아래와 같이 요청을 보내는 것과 같습니다.​  
이처럼 주소와 함께 HTTP 메서드를 같이 보낼 수 있습니다.​   

<img width="930" alt="image" src="https://github.com/user-attachments/assets/a0bbf957-cd47-4810-b629-7853570670cb" />

<img width="928" alt="image" src="https://github.com/user-attachments/assets/c6328d6b-0a8c-451d-a9fb-9516c0f19d05" />  

HTTP 메서드의 멱등성은 동일한 요청을 한번 보내는 것과 여러번 보내는 것이 서로 동일한 효과를 지니며, 서버의 상태도 동일하게 남을 경우 멱등하다고 얘기할 수 있습니다.​  
대표적으로 멱등한 메서드는 GET, HEAD, PUT, DELETE 등이 있습니다.​  
예로들어, PUT은 여러번 호출해도 매번 같은 리소스로 업데이트되기때문에 결과가 달라지지않습니다.​   
하지만 서버 데이터를 변경하는 POST, PATCH는 호출할때마다 응답이 달라지기 때문에 멱등하지않습니다.​   

<img width="931" alt="image" src="https://github.com/user-attachments/assets/4ae34fd1-7610-4fc8-a747-915440812d90" />   

이러한 멱등성 개념은 HTTP 메서드 선택시 고려해야할 중요한 설계 요소 중 하나입니다.​   
예를 들어 멱등한 결제 API의 경우엔 안심하고 여러번 요청할 수 있고, 중복 요청으로 발생하는 문제를 방지할 수 있습니다.   ​
<img width="930" alt="image" src="https://github.com/user-attachments/assets/210651e9-dab8-49eb-80fd-36e05ea3c322" />
