[pipex](https://www.notion.so/pipex-991b46140b504e32897b04c204b86d6e#1f5b5cfe5e7943abbd94df95454116c7)
- makefile 구현 : $(NAME), all, clean, fclean and re.
- 프로젝트에 보너스를 제출하려면 Makefile에 규칙 보너스를 포함해야 합니다.
  금지된 모든 헤더, 라이브러리 또는 함수를 추가합니다.
  프로젝트의 주요 부분 보너스는 다른 파일 즉 보너스 안에 있어야 한다.{c/h}입니다.
  필수부품평가와 보너스부품평가는 별도로 진행됩니다.
- 실행 파일이름은 pipex
- 이런 커맨드 오류 처리 :  < file1 cmd1 | cmd2 > file2
- [wait, waitpid](https://codetravel.tistory.com/42) : waitpid 가 더 많은 기능 [다른링크](https://codingdog.tistory.com/entry/%EB%A6%AC%EB%88%85%EC%8A%A4-waitpid-%ED%95%A8%EC%88%98-%EC%9E%90%EC%8B%9D-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4%EB%A5%BC-%EA%B8%B0%EB%8B%A4%EB%A6%B0%EB%8B%A4)
- [fork](https://thdev.net/176)

- [pipe](https://reakwon.tistory.com/80)

- [dup, dup2](https://reakwon.tistory.com/104)

  `     ret=dup2(fd1,STDOUT_FILENO);` 뒤에 있는 것이 앞에 있는거 가르킴

- [execve](https://www.it-note.kr/157)

- [perror](https://woogyun.tistory.com/357)
- [strerror](https://modoocode.com/105)

---

- fd

  | 파일디스크립터 | 목적      | POSIX 이름    | stdio 스트림 |
  | -------------- | --------- | ------------- | ------------ |
  | 0              | 표준 입력 | STDIN_FILENO  | stdin        |
  | 1              | 표준 출력 | STDOUT_FILENO | stdout       |
  | 2              | 표준 에러 | STDERR_FILENO | stderr       |

---

- 권한

| ---     | owner       | group       | others      |
| ------- | ----------- | ----------- | ----------- |
| access  | r	w	x | r	w	x | r	w	x |
| binary  | 1	0	0 | 1	0	0 | 1	0	0 |
| decimal | 4	2	0 | 4	2	0 | 4	0	0 |
| total   | 6           | 4           | 4           |

---

- 파이프라인 < file1 cmd1 | cmd2 

​	file2를 실행하면 file1의 내용이 표준입력으로 cmd1 프로세스에 전달되고, cmd1의 처리 결과는 표준출력을 	통해 cmd2로, cmd2의 처리 결과는 표준 출력 대신 file2로 전달되는 데이터 흐름임.

```c
file1 ------> cmd1 -----------> cmd2 -----> file2
             ^    ^            ^    ^
        (stdin)  (stdout) (stdin)  (stdout)
```

---

- fork 함수

  ```c
  pid_t	pid;
  pid = fork();
  ```

  fork 리턴 : 부모에게 자식 주소를.	자식에게 0.

---

  WIFEXITED(status) : 자식이 정상적으로 종료되었다면 non-zero 이다.

---

C 프로그램에서는 environ이라는 전역 변수가 미리 만들어져 있으며 이를 통해 환경 변수 목록을 확인할 수 있음.

 다른 곳에서 미리 선언한 상태이므로 extern 문으로 environ 변수를 참조하면 환경 변수 목록을 확인할 수 있음.

