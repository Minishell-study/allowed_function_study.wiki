## <필요한 헤더>
#include <unistd.h>
#include <sys/stat.h>
#include <sys/types.h>


## <함수 원형>
int stat(const char *filepath, struct stat *statbuf);
int fstat(int fd, struct stat *statbuf);
int lstat(const char *filepath, struct stat *statbuf);