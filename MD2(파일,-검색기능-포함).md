# 1.파일 저장
## 구현: 저장 된 데이터를 저장하는 파일 
* =메뉴판 6번을 누르면 지금까지 저장된 데이터가 파일로 저장된다. 
* * > *     void saveStudent(Attendance *s, int count){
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
* * > *     int loadStudent(Attendance *s){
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
# 3.이름으로 검색
## 구현: 저장된 데이터를 검색하는 기능3가지 중에 이름으로 검색하는 코드
* =메뉴판 7번을 누르면 저장된 데이터 중에 스캔받은 이름과 동일한 데이터의 정보를 찾아준다. 
* * > *         void searchStudent(Attendance *s, int count){
* * > *         int scnt = 0;
* * > *         char search[20];
* * > *         int i = 0;

* * > *         printf("검색할 학생이름을 입력해주세요: ");
* * > *         scanf("%s", search);

* * > *         printf("******************************\n");
* * > *         printf(" \nno. 학번 이름     출석    지각\n");
* * > *         for(i=0; i<count; i++){
* * > *                 if(s[i].studentno == -1) continue;
* * > *                 if(strstr(s[i].name, search)){
* * > *                         printf("%2d)", i+1);
* * > *                         readStudent(s[i]);
* * > *                         scnt++;
* * > *                 }
* * > *         }
* * > *         if(scnt == 0) printf("=> 검색된 데이터 없음!\n");
* * > * }
![](https://postfiles.pstatic.net/MjAyMTA1MTVfMjYg/MDAxNjIxMDY1NjI2MDg1.hxkyLM_Pfc0hTq5G-xJ3i_zVu_weJL7n37KYxA2y-QQg.4XY-n_OR26w_iMzmqCREAeo_Be2wDI8xMOJputLmcBwg.PNG.shr504/학생_명으로_검색.png?type=w966)
# 4.학번으로 검색
## 구현: 저장된 데이터를 검색하는 기능3가지 중에 학번으로 검색하는 코드
* =메뉴판 8번을 누르면 저장된 데이터 중에 스캔받은 학번과 동일한 데이터의 정보를 찾아준다. 
* * > *         void searchStudentNo(Attendance *s, int count){
* * > *         int scnt = 0;
* * > *         int num = 0;
* * > *         int i = 0;
* * > *         printf("검색할 학생의 학번을 입력해주세요: ");
* * > *         scanf("%d", &num);
* * > *         printf("******************************\n");
* * > *         printf(" \nno. 학번 이름     출석    지각\n");
* * > *         for(i=0; i< count; i++){
* * > *                 if(s[i].studentno == -1) continue;
* * > *                 if(num == s[i].studentno){
* * > *                         printf("%2d) ", i+1);
* * > *                         readStudent(s[i]);
* * > *                         scnt++;
* * > *                 }
* * > *         }
* * > *         if(scnt==0) printf("=> 검색된 데이터가 없음!\n");
* * > *         }
![](https://postfiles.pstatic.net/MjAyMTA1MTVfMTc4/MDAxNjIxMDY1NjQyODg5.8KL4JoTz844Qs0tR4aJAZbHjHjWzfgJB4vIQqDqQdX8g.4s5bdfOmxoQbt0ZpdZra6ynHR_NJW5XonrRFDkp_Atsg.PNG.shr504/학번으로_검색.png?type=w966)
# 4.출석으로 검색
## 구현: 저장된 데이터를 검색하는 기능3가지 중에 출석으로 검색하는 코드
* =메뉴판 9번을 누르면 저장된 데이터 중에 스캔받은 출석횟수와 동일한 출석 횟수데이터의 정보를 찾아준다. 
* * > *         void searchAttendanceNo(Attendance *s, int count){
* * > *         int scnt = 0;
* * > *         int attno = 0;
* * > *         int i = 0 ;

* * > *         printf("출석 횟수를 입력해주세요(n번 이상 출석한 학생 모두 출력): ");
* * > *         scanf("%d", &attno);

* * > *         printf("******************************\n");
* * > *         printf(" \nno. 학번 이름     출석    지각\n");

* * > *         for(i=0; i<count; i++){
* * > *                 if(s[i].studentno==-1) continue;
* * > *                 if(s[i].attendance >= attno){
* * > *                         printf("%2d) ", i+1);
* * > *                         readStudent(s[i]);
* * > *                         scnt++;
* * > *                 }
* * > *         }        
* * > *         if(scnt == 0) printf("=> 검색된 데이터 없음\n");
* * > *         }
![](https://postfiles.pstatic.net/MjAyMTA1MTVfMTcy/MDAxNjIxMDY1NjY1NzQ5.bqdLwcElQqkyXUoWg2Af6PuszMFMZkVHg5W_oKSFwPMg.9Iaui64PpDdWIhS-Z6SinD0jELEjOSQjKsnVUWuzLigg.PNG.shr504/출석_횟수로_검색.png?type=w966)