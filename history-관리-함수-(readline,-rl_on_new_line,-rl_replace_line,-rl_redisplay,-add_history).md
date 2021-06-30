# 필요한 헤더
       #include <stdio.h>
       #include <readline/readline.h>
       #include <readline/history.h>

-----
# 문제발견
1. add_history(str) 을 하면 히스토리 구조체에 str 을 추가해준다는데, 해당 구조체를 어떻게 선언하고 확인하는지 모르겟다 ㅠㅠ

-----
# 문제 해결
- brew install readline 을 통해 리드라인 헤더를 설치하고 관련 플래그를 추가하여 컴파일해야한다.
-----
# readline
       char * readline (const char *prompt);
       프롬프트로 쓰는 문자열을 prompt 로 보내주면 prompt 를 띄우고 read 를 대기한다. stdin 에 \n 이 들어오면 그 때 까지 입력된 문자열을 char * 로 리턴해준다.
       이 반환값은 말록되어있으므로 사용 후 free 해줘야한다.

# add_history
       void add_history (char *line);
       readline 으로 불러온 char *line 를 인자로 넣으면 history 구조체에 추가해준다.(히스토리 목록 마지막에 추가. 알아서 관리됨.)
       이 구조체는 <readline/history.h> 에 내장되어있다.

```
The history list is an array of history entries. A history entry is declared as follows:

typedef struct _hist_entry
{
  char *line;
  char *data;
}              HIST_ENTRY;

The history list itself might therefore be declared as

HIST_ENTRY **the_history_list;

typedef struct _hist_state {
  HIST_ENTRY  **entries;         /* Pointer to the entries themselves. */
  int         offset;            /* The location pointer within this array. */
  int         length;            /* Number of elements within this array. */
  int         size;              /* Number of slots allocated to this array. */
  int         flags;
}               HISTORY_STATE;
```
# rl_on_new_line
       int rl_on_new_line (void);
       Tell the update functions that we have moved onto a new (empty) line, usually after outputting a newline.
       터미널에서 문장을 쓴 뒤에 이 함수를 쓰면 다음 문장을 쓸 수 있도록 이동된다.???
       -> 맞는거같기도하고 아닌것같기도하고... 조금 더 테스트 해본 뒤 다시 정리 예정.

# rl_replace_line
       void rl_replace_line (const char *text, int clear_undo);
       Replace the contents of rl_line_buffer with text. The point and mark are preserved, if possible. 
       If clear_undo is non-zero, the undo list associated with the current line is cleared.
       rl_line_buffer 에 있던 문장이 인자로 보낸 text 로 대체된다.
       두번째 인자에 보낸 clear_undo 가 0 이 아니면 현재 보고있는 line 기준으로 clear_undo 에 보낸 값에 대한 리스트의 내용을 지운다.
       _추측 ) 히스토리 추적 중 현재 확인하고있는 내용에서 수정하게되면, 기존의 내용이 txt 로 대체되는 것 같다._
       _추측 ) clear_undo 에 값이 있으면 그 위치부터 바꾸는 것이 아닐까?..._
       _추측 ) 0 이면 line[0]인 위치부터 지우고 txt 를 넣고 i 를 넣으면 line[i] 인 위치부터 뒤로 지우고 txt 를 넣는 방식으로?...._
       -> 아니었다. 자세한 내용은 조금 더 테스트 해본 뒤 다시 정리 예정.

# rl_redisplay
       void rl_redisplay (void);
       Change what's displayed on the screen to reflect the current contents of rl_line_buffer.
       rl_line_buffer 에 있는 content 를 터미널 디스플레이에 출력되도록 변경한다.
       _추측 ) 위아래 화살표 키를 눌렀을 때 히스토리 저장해둔 rl_line_buffer 를 변경하면서 해당 rl_line_buffer 에 저장되어있는 문자열이 보이도록 히스토리 관리가 되는 것이 아닐까??_
       -> 아니었다. 자세한 내용은 조금 더 테스트 해본 뒤 다시 정리 예정.
***


# 참고 사이트
https://tiswww.case.edu/php/chet/readline/readline.html

http://www.math.utah.edu/docs/info/hist_2.html

https://man7.org/linux/man-pages/man3/readline.3.html