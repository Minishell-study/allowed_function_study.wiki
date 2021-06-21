## <필요한 헤더>
#include <unistd.h><br/>
#include <sys/stat.h><br/>
#include <sys/types.h><br/>


***


## <함수 원형>
int stat(const char *filepath, struct stat *statbuf);<br/>
int fstat(int fd, struct stat *statbuf);<br/>
int lstat(const char *filepath, struct stat *statbuf);<br/>


***

## <활용 예제>

### **1. stat 함수**
[stat 함수 활용 출처](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=cosmo1492&logNo=120031086789)
```c
int get_file_length( char *fn )

{

    struct stat sbuf;
    int   len;

    if( stat( fn, &sbuf ) )
    {
       printf("File %s stat error\n", fn );
        len = 0;
    }
    else
    {
        printf("File size = %d\n", sbuf.st_size );

        len = sbuf.st_size;
    }

    return len;

}
```