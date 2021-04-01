
# minishell 허용함수 목록 _by skim
##### (사용해야 할 헤더나 기본적 동작들을 스터디하고, 해당 페이지에 정렬하여 정리할 목적으로 운용합니다)



---
---
(조금 찾아본 함수들!)


- int **printf**(const char *format, ...);
    - #incldue <stdio.h>
- void ***malloc**(size_t size);
    - #include <stdlib.h>
- void **free**(void *ptr);
    - #include <stdlib.h>
- ssize_t **write**(int fd, const void *buf, size_t count);
    - #include <unistd.h>
- int **open**(const char *pathname, int flags);
    - #include <sys/stat.h>
    - #include <fcntl.h>
- ssize_t **read**(int fd, void *buf, size_t count);
    - #include <unistd.h>
- int **close**(int fd);
    - #include <unistd.h>
- pid_t **fork**(void);
    - #include <unistd.h>
    - 프로세스를 호출하고자 할 때 사용
- pid_t **wait**(int *wstatus);
    - #include <sys/wait.h>
    - 자식 프로세스가 종료 될 때까지 기다릴 수 있다.
- pid_t **waitpid**(pid_t pid, int *wstatus, int options);
    - #include <sys/wait.h>
    - 기다릴 자식 프로세스를 좀 더 상세히 지정할 수 있음
- pid_t **wait3**(int *wstatus, int options, struct rusage *rusage);
    - #include <sys/types.h>
    - #include <sys/time.h>
    - #include <sys/resource.h>
    - #include <sys/wait.h>
    - 사용자 시간 정보를 확인 할 수 있음
- pid_t **wait4**(pid_t pid, int *wstatus, int options,struct rusage *rusage);
    - #include <sys/types.h>
    - #include <sys/time.h>
    - #include <sys/resource.h>
    - #include <sys/wait.h>
    - 해당 pid만을 기다림

---
---
(아직 찾아보지 못한 함수들 !)

- signal
- kill
- exit
- getcwd
- chdir
- stat
- lstat
- fstat
- execve
- dup
- dup2
- pipe
- opendir
- readdir
- closedir
- strerror
- errno
- isatty
- ttyname
- ttyslot
- ioctl
- getenv
- tcsetattr
- tcgetattr
- tgetent
- tgetflag
- tgetnum
- tgetstr
- tgoto
- tputs