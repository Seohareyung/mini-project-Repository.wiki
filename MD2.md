# 9.파일 저장
## 구현: 저장 된 데이터를 저장하는 파일 
* =메뉴판 6번을 누르면 지금까지 저장된 데이터가 파일로 저장된다. 
* * > * void saveData(Attendance *s, int count){
* * > *     FILE *fp;
* * > *     fp = fopen("attendance.txt","wt");
* * > *     for(int i =0;i<count;i++){
* * > *         if(s[i].attendance == -1) continue;
* * > *         fprintf(fp,"%d %s %d %d\n",s[i].studentno, s[i].name, s[i].attendance, s[i].late);
* * > *     }
* * > *         fclose(fp);
* * > *         printf("저장됨!\n");

* * > * }

![](https://postfiles.pstatic.net/MjAyMTA1MTVfMSAg/MDAxNjIxMDY1MzQxMTIx.k1gvyj0ADYZtmLVb566YpvfWq5se8PZVyOSAFWX1WVwg.kCIHfg-Ppa1_3gXnZtZbozR50myYcpA7tm9oVPo66uIg.PNG.shr504/스크린샷_2021-05-15_오후_4.53.43.png?type=w966)