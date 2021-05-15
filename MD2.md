# 1.파일 저장
## 구현: 저장 된 데이터를 저장하는 파일 
* =메뉴판 6번을 누르면 지금까지 저장된 데이터가 파일로 저장된다. 
* * > *     void saveData(Attendance *s, int count){
* * > *     FILE *fp;
* * > *     fp = fopen("attendance.txt","wt");
* * > *     for(int i =0;i<count;i++){
* * > *         if(s[i].attendance == -1) continue;
* * > *         fprintf(fp,"%d %s %d %d\n",s[i].studentno, s[i].name, s[i].attendance, s[i].late);
* * > *     }
* * > *         fclose(fp);
* * > *         printf("저장됨!\n");
* * > *     }

![](https://postfiles.pstatic.net/MjAyMTA1MTVfMSAg/MDAxNjIxMDY1MzQxMTIx.k1gvyj0ADYZtmLVb566YpvfWq5se8PZVyOSAFWX1WVwg.kCIHfg-Ppa1_3gXnZtZbozR50myYcpA7tm9oVPo66uIg.PNG.shr504/스크린샷_2021-05-15_오후_4.53.43.png?type=w966)
# 2.파일 load
## 구현: 저장 된 파일을 프린트 해주는 코드
* =지금까지 저장된 파일의 내용을 조회해주고, 만약 파일이 비어있다면 비었다고 알려준다.
* * > *     int loadData(Attendance *s){
* * > *     FILE *fp;
* * > *     fp = fopen("attendance.txt","rt");
* * > *     int i =0;
* * > *     if(fp == NULL){
* * > *         printf("=> 파일 없음!\n");
* * > *     }
* * > *     else {
* * > *         for (i=0;i<100;i++){
* * > *             fscanf(fp, "%d", &s[i].studentno);
* * > *             if(feof(fp)) break;
* * > *             fscanf(fp, "%s %d %d", s[i].name, &s[i].attendance, &s[i].late);
* * > *         }
* * > *         fclose(fp);
* * > *         printf("=> 로딩 성공\n");
* * > *     }return i;
* * > * }
![](https://postfiles.pstatic.net/MjAyMTA1MTVfMTIg/MDAxNjIxMDY1MzI1Njkz.4B9AZKmHCjsxRxLQTvKPj2z0oPEEoaMAPZAxOElobdsg.8UdqiME9-zWB7y0yltJRLpz3krHOjs5Yju8RAEzKiacg.PNG.shr504/스크린샷_2021-05-15_오후_4.50.50.png?type=w966)

