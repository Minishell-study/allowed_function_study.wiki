# <stat 함수 기능>
지정한 파일의 정보를 담고 있는 stat 구조체를 얻어주는 시스템 함수<br/>

***

## <필요한 헤더>
```c
#include <unistd.h>
#include <sys/stat.h>
#include <sys/types.h>
```
***

## <함수 역할>
**stat(2)** <br/>-> 파일을 filepath로 지정<br/><br/>
**fstat(2)** <br/>-> 파일을 fd 넘버로 지정<br/><br/>
**lstat(2)**<br/> 
-> 파일을 filepath로 지정하되, 지정된 파일이 심볼릭 링크 파일이면 링크파일 자체에 대한 정보를 얻음<br/>
-> stat(2)함수로 심볼릭 링크 파일을 지정하게 되면 링크파일이 가리키는 파일에 대한 정보를 얻음
<br/> <br/> 
## <함수 원형>
```c
int stat(const char *filepath, struct stat *statbuf);
int fstat(int fd, struct stat *statbuf);
int lstat(const char *filepath, struct stat *statbuf);
```

### **매개변수**<br/>
**filepath** - stat을 얻고자 하는 파일의 경로<br/><br/>
**statbuf** - stat을 주입받을 주소<br/><br/>
**fd** - stat을 얻고자 하는 파일의 파일 디스크립터<br/><br/>

### **반환값**<br/>
성공 시 0 리턴<br/>
에러 시 -1 리턴 && errno 설정 <- ?<br/><br/>
이 때 각 함수의 두 번째 인자인 struct stat *statbuf의 구조
```c
struct stat {
      dev_t         st_dev;      /* ID of device containing file */
      ino_t         st_ino;      /* inode number */
      mode_t        st_mode;     /* protection */
      nlink_t       st_nlink;    /* number of hard links */
      uid_t         st_uid;      /* user ID of owner */
      gid_t         st_gid;      /* group ID of owner */
      dev_t         st_rdev;     /* device type (if inode device) */
      off_t         st_size;     /* total size, in bytes */
      unsigned long st_blksize;  /* blocksize for filesystem I/O */
      unsigned long st_blocks;   /* number of (512B)blocks allocated */
      time_t        st_atime;    /* time of last access */
      time_t        st_mtime;    /* time of last modification */
      time_t        st_ctime;    /* time of last change */
};
```
[본 함수에 대한 보다 자세한 내용](https://bodamnury.tistory.com/37)


***

## <활용 예제>

1.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>

int main(int ac, char **av)
{

    struct stat sbuf;
    int   len;

    if( stat(av[1], &sbuf ) )
    {
       printf("File %s stat error\n", av[1] );
        len = 0;
    }
    else
        printf("time of last change = %ld\n", sbuf.st_ctime ); // 파일이 언제 마지막으로 수정됐는지
    return (0);
}
```
**결과**<br/>
![결과임](https://postfiles.pstatic.net/MjAyMTA2MjFfMTI4/MDAxNjI0Mjc5NzQ0Mzkz.KHbHpKO53lTkkG9PviRVlohjPsi7BnJi2GcQDObY5D0g.xSn7C8YayzYxCiXMujxtppWksY3LDvlwhOp2qlTxoHEg.PNG.bodri96/Screen_Shot_2021-06-21_at_9.48.47_PM.png?type=w773)

[함수 활용 출처](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=cosmo1492&logNo=120031086789)

2.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>

int main(int argc, char *argv[]) {
    struct stat statbuf;

    if (stat(argv[1], &statbuf) < 0) {
        fprintf(stderr, "stat error\n");
        exit(1);
    }

    // statbuf.st_size = 파일의 크기
    printf("%s %ld bytes\n", argv[1], statbuf.st_size);

    exit(0);
}
```
**결과**<br/>
![예제 결과임](https://postfiles.pstatic.net/MjAyMTA2MjFfNjAg/MDAxNjI0Mjc5MjYyMjkz.zSiiXjBJs9nCyk3XaFggiVP05wFfTIvuoN86jtB3rC4g.dSCxx-vmfY8jHWxjAfrNE49JlKzWhOVZgVhrYxcemJYg.PNG.bodri96/Screen_Shot_2021-06-21_at_9.40.46_PM.png?type=w773)

![파일이 현 경로에 있지 않을 때 -> 경로 지정해주면 ㅇㅋ](https://postfiles.pstatic.net/MjAyMTA2MjFfMTQz/MDAxNjI0Mjc5MDI5NTg5.gO1-9h5sdTV1W7og99a9f7GJWos0oF0xsgCL4fopODEg.dvWRQKC_SKCf56CMJOiNNDU7GE2g_kNvCpYaNVj3Hrkg.PNG.bodri96/Screen_Shot_2021-06-21_at_9.36.49_PM.png?type=w773)<br/>
[더 많은 예제는? 여기!](https://bubble-dev.tistory.com/entry/CC-stat2-lstat2-fstat2)

***

## <추가 stat 참고자료>
[stat onlinepubs](https://pubs.opengroup.org/onlinepubs/7908799/xsh/stat.html)<br/>
[c언어 파일 정보 읽기 함수 - stat(), lstat(), fstat()](https://bodamnury.tistory.com/37)<br/>

***

## <추가 도움이 되는 정보들>
[minishell 허용 함수 정리 - kchoi](https://42kchoi.tistory.com/259?category=953120)<br/>
[터미널 제어를 통해 한 글자씩 입력 받는 getch() 만들기 (커서) - hyeonski](hyeonski.tistory.com/5)<br/>