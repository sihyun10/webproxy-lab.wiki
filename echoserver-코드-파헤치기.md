echoserveri.c 파일은 클라이언트가 보낸 데이터를 받아 그대로 다시 보내주는 프로그램이다.  
이 서버는 반복형 echo server (**iterative server**)이다.  

### 전체 동작 과정  

```c
int main(int argc, char **argv)
{
  int listenfd, connfd;
  socklen_t clientlen;
  struct sockaddr_storage clientaddr;
  char client_hostname[MAXLINE], client_port[MAXLINE];

  if (argc != 2) {
    fprintf(stderr, "usage: %s <port>\n", argv[0]);
    exit(0);
  }

  listenfd = Open_listenfd(argv[1]);
  while (1) {
    clientlen = sizeof(struct sockaddr_storage);
    connfd = Accept(listenfd, (SA *)&clientaddr, &clientlen);

    Getnameinfo((SA *)&clientaddr, clientlen, client_hostname, MAXLINE, client_port, MAXLINE, 0);
    printf("Connected to (%s, %s)\n", client_hostname, client_port);

    echo(connfd);
    Close(connfd);
  }
  exit(0);
}
```

1. `Open_listenfd(argv[1])`를 호출해 서버가 사용할 소켓을 생성한다.  
  1-1. socket(), bind(), listen() 과정을 모두 수행한다.  
  1-2. 이 소켓은 클라이언트 연결 요청을 listen(수신)할 준비가 된 상태이다.  

2. 클라이언트 연결 대기 (무한 루프)  
  2-1. while(1) 무한 루프를 돌며 계속해서 클라이언트의 연결 요청을 수락한다.  
  2-2. `Accept()`함수를 호출하면 클라이언트가 접속할 때까지 대기한다.  
  2-3. 연결에 성공하면 클라이언트와 통신할 수 있는 새로운 소켓 `connfd`가 생성된다.  

3. `echo()`호출해 클라이언트와의 통신을 처리해준다.  
4. `echo()`함수가 끝나면 `Close(connfd)`를 호출해 해당 클라이언트와의 연결을 종료시킨다.  
5. 이후 또 루프로 돌아가 다시 `Accept()`함수를 호출해 다음 클라이언트의 연결 요청을 기다린다.


위 과정이 계속 무한 루프를 돌면서 여러 클라이언트의 요청을 순차적으로 처리해준다.  
즉 서버는 꺼지지 않고 계속 실행중인것이다.  

이 echo server는 동시에 여러 클라이언트를 처리해주지 못한다.  
한 클라이언트가 처리되는 동안 다른 클라이언트는 대기해야하기때문이다.  

---

### open_listenfd() 함수   

서버가 클라이언트의 연결 요청을 받을 수 있도록 **listening socket**을 생성하는 함수이다.   
`socket()`, `bind()`, `listen()` 과정을 모두 수행한다. 

```c
/*  
 * open_listenfd - Open and return a listening socket on port. This
 *     function is reentrant and protocol-independent.
 *
 *     On error, returns: 
 *       -2 for getaddrinfo error
 *       -1 with errno set for other errors.
 */
/* $begin open_listenfd */
int open_listenfd(char *port) 
{
    struct addrinfo hints, *listp, *p;
    int listenfd, rc, optval=1;

    /* Get a list of potential server addresses */
    memset(&hints, 0, sizeof(struct addrinfo));
    hints.ai_socktype = SOCK_STREAM;             /* Accept connections */
    hints.ai_flags = AI_PASSIVE | AI_ADDRCONFIG; /* ... on any IP address */
    hints.ai_flags |= AI_NUMERICSERV;            /* ... using port number */
    if ((rc = getaddrinfo(NULL, port, &hints, &listp)) != 0) {
        fprintf(stderr, "getaddrinfo failed (port %s): %s\n", port, gai_strerror(rc));
        return -2;
    }

    /* Walk the list for one that we can bind to */
    for (p = listp; p; p = p->ai_next) {
        /* Create a socket descriptor */
        if ((listenfd = socket(p->ai_family, p->ai_socktype, p->ai_protocol)) < 0) 
            continue;  /* Socket failed, try the next */

        /* Eliminates "Address already in use" error from bind */
        setsockopt(listenfd, SOL_SOCKET, SO_REUSEADDR,    //line:netp:csapp:setsockopt
                   (const void *)&optval , sizeof(int));

        /* Bind the descriptor to the address */
        if (bind(listenfd, p->ai_addr, p->ai_addrlen) == 0)
            break; /* Success */
        if (close(listenfd) < 0) { /* Bind failed, try the next */
            fprintf(stderr, "open_listenfd close failed: %s\n", strerror(errno));
            return -1;
        }
    }


    /* Clean up */
    freeaddrinfo(listp);
    if (!p) /* No address worked */
        return -1;

    /* Make it a listening socket ready to accept connection requests */
    if (listen(listenfd, LISTENQ) < 0) {
        close(listenfd);
	return -1;
    }
    return listenfd;
}
/* $end open_listenfd */
```  

<br>

### echo() 함수  

```c
void echo(int connfd) 
{
  size_t n;
  char buf[MAXLINE];
  rio_t rio;

  Rio_readinitb(&rio, connfd);
  while ((n = Rio_readlineb(&rio, buf, MAXLINE)) != 0) {
    printf("server received %d bytes\n", (int)n);
    Rio_writen(connfd, buf, n);
  }
}
```

클라이언트가 보낸 데이터를 한 줄씩 읽어서 (`Rio_readlineb`)  
받은 바이트 수를 출력 후에 같은 내용을 클라이언트에게 다시 보낸다. (`Rio_writen`)  