echoclient.c 파일은 Echo 서버와 통신하는 클라이언트 프로그램이다.   
클라이언트가 입력한 문자열을 서버로 전송하게 되면 서버는 받은 문자열을 그대로 다시 클라이언트에게 돌려주는 (`echo`) 방식으로 동작한다.  

### 전체 동작 과정  

1. 사용자로부터 호스트명(host), 포트번호(port)를 입력받는다.
```
./echoclient <host> <port>

# 사용 예시
./echoclient localhost 12345
```  
2. 해당 서버에 연결을 시도함  
3. 표준 입력(키보드 입력)으로부터 한 줄을 입력받는다.  
4. 입력받은 문자열을 서버로 보낸다.  
5. 서버가 돌려주는 응답 문자열을 읽는다.  
6. 해당 문자열을 출력한다.  
7. 위 과정을 반복하다가 **EOF** (Ctrl + D)를 만나면 종료한다.   

즉 client가 입력한 값을 서버에 전송하여 서버가 그대로 echo 응답한다. 그 응답한 값을 클라이언트가 읽어서 출력한다.

---

### 코드 파헤치기  

```c
  if (argc != 3) {
    fprintf(stderr, "usage: %s <host> <port> \n", argv[0]);
    exit(0);
  }
```

인자 수가 3개가 아닐 경우, 에러 메시지 출력 후에 종료시킨다.  

```c
  host = argv[1];
  port = argv[2];
```

입력받은 호스트명(host), 포트번호(port)를 변수에 저장한다.  

<br>

```c
  clientfd = Open_clientfd(host,port);
```  

서버(host, port)에 connect 시도해서 성공하면 clientfd(클라이언트 소켓 디스크립터)를 반환한다.  

### ▶︎ csapp.c 파일의 코드 - open_clientfd(), Open_clientfd()   

클라이언트에서 서버에 연결을 생성하는 함수이다.  

**hostname**과 **port**에 해당하는 서버에 연결을 시도하여,  
성공하면 **연결된 소켓 디스크립터를 반환**, 실패하면 에러 코드를 반환 해준다.

```c
/*
 * open_clientfd - Open connection to server at <hostname, port> and
 *     return a socket descriptor ready for reading and writing. This
 *     function is reentrant and protocol-independent.
 *
 *     On error, returns: 
 *       -2 for getaddrinfo error
 *       -1 with errno set for other errors.
 */
/* $begin open_clientfd */
int open_clientfd(char *hostname, char *port) {
    int clientfd, rc;
    struct addrinfo hints, *listp, *p;

    /* Get a list of potential server addresses */
    memset(&hints, 0, sizeof(struct addrinfo));
    hints.ai_socktype = SOCK_STREAM;  /* Open a connection */
    hints.ai_flags = AI_NUMERICSERV;  /* ... using a numeric port arg. */
    hints.ai_flags |= AI_ADDRCONFIG;  /* Recommended for connections */
    if ((rc = getaddrinfo(hostname, port, &hints, &listp)) != 0) {
        fprintf(stderr, "getaddrinfo failed (%s:%s): %s\n", hostname, port, gai_strerror(rc));
        return -2;
    }
  
    /* Walk the list for one that we can successfully connect to */
    for (p = listp; p; p = p->ai_next) {
        /* Create a socket descriptor */
        if ((clientfd = socket(p->ai_family, p->ai_socktype, p->ai_protocol)) < 0) 
            continue; /* Socket failed, try the next */

        /* Connect to the server */
        if (connect(clientfd, p->ai_addr, p->ai_addrlen) != -1) 
            break; /* Success */
        if (close(clientfd) < 0) { /* Connect failed, try another */  //line:netp:openclientfd:closefd
            fprintf(stderr, "open_clientfd: close failed: %s\n", strerror(errno));
            return -1;
        } 
    } 

    /* Clean up */
    freeaddrinfo(listp);
    if (!p) /* All connects failed */
        return -1;
    else    /* The last connect succeeded */
        return clientfd;
}
/* $end open_clientfd */
```  

`getaddrinfo`함수로 `hostname`, `port`에 대해 **가능한 서버 주소 리스트**를 얻어서 `listp`에 저장한다.  
실패하면 `-2`를 반환한다.  

반복문을 돌면서 socket ➔ connect 시도한다.  
연결에 성공하면 `clientfd`를 반환해준다.

```c
/****************************************************
 * Wrappers for reentrant protocol-independent helpers
 ****************************************************/
int Open_clientfd(char *hostname, char *port) 
{
    int rc;

    if ((rc = open_clientfd(hostname, port)) < 0) 
	unix_error("Open_clientfd error");
    return rc;
}
```

#### 🧐 왜 Wrapper 함수(`Open_clientfd`)를 구현해뒀을까?   

`oepn_clientfd(char *hostname, char *port)` 이 함수는 클라이언트 소켓을 생성하고 서버에 연결하는 실제 기능이 담겨있는 함수다.  
시스템 호출들이 실패하게 되면 `-1`을 return하고, 사용자가 직접 오류처리를 해주어야한다.   

```c
int fd = open_clientfd(~~~);
if (fd < 0) {
  fprintf(stderr, "연결 실패함\n");
  //오류 처리
}
``` 

`Open_clientfd(char *hostname, char *port)` 즉 `open_clientfd`함수를 감싸서 오류 처리를 대신 해주는 Wrapper 함수이다.  
이 함수를 가져다쓰게되면 사용자 측에서 직접 오류처리를 해줄 필요가 없다.   
오류 시 프로그램을 종료시켜주기 때문이다.    

<br>

```c
  while (Fgets(buf, MAXLINE, stdin) != NULL) {
    Rio_writen(clientfd, buf, strlen(buf));
    Rio_readlineb(&rio, buf, MAXLINE);
    Fputs(buf, stdout);
  }
```

while()문을 통해 **EOF(Ctrl + D)** 가 발생할때까지 계속 사용자로부터 한 줄 입력받는다.   
`Rio_writen` : 서버에 입력 문자열을 전송 (write)   
`Rio_readlineb` : 서버로부터 한 줄 응답을 읽음 (read)  
`Fputs` : 서버가 응답한 문자열을 표준 출력에 출력함