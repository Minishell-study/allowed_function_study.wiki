# 필요한 헤더
       #include <stdio.h>
       #include <readline/readline.h>
       #include <readline/history.h>

# readline
       char * readline (const char *prompt);
       프롬프트로 쓰는 문자열을 prompt 로 보내주면 현재 커서가 있는 위치의 문자 중 프롬프트 부분을 제외하고 char * 로 리턴해준다.

# add_history
       void add_history (char *string);
       readline 으로 불러온 char *string 를 인자로 넣으면 history 구조체에 추가해준다.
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

# rl_replace_line
       void rl_replace_line (const char *text, int clear_undo);
       Replace the contents of rl_line_buffer with text. The point and mark are preserved, if possible. 
       If clear_undo is non-zero, the undo list associated with the current line is cleared.


# rl_redisplay
       void rl_redisplay (void);
       Change what's displayed on the screen to reflect the current contents of rl_line_buffer.

# 참고 사이트
https://tiswww.case.edu/php/chet/readline/readline.html

http://www.math.utah.edu/docs/info/hist_2.html