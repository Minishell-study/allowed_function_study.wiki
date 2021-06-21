## <필요한 헤더>
#include <unistd.h><br/>
#include <sys/stat.h><br/>
#include <sys/types.h><br/>


## <함수 원형>
int stat(const char *filepath, struct stat *statbuf);<br/>
int fstat(int fd, struct stat *statbuf);<br/>
int lstat(const char *filepath, struct stat *statbuf);<br/>