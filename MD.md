
# 1.학생 정보 조회
## 구현: 저장 된 데이터를 하나씩 읽어오는 코드
* =메뉴판 1번을 누르면 지금까지 저장된 학생들의 정보가 조회 가능하다.
* * > *       void listStudent(Attendance *s, int count){
* * > * 	int i = 0;
* * > *     	printf("******************************\n");
* * > *     	printf("  학번 이름  출석  지각\n");
* * > *     	for (i = 0; i < count; i++)
* * > *     	{
* * > * 		if (s[i].studentno <=0) continue;
* * > *         	printf("%2d ", i + 1);
* * > *         	readStudent(s[i]);
* * > *     }
* * > * }
* 결과:
* ![](https://postfiles.pstatic.net/MjAyMTA1MDlfMTYw/MDAxNjIwNTY1NTIyNzA1.GnDnJpcUHsMHNaiyG2jX8m7lIxKCwcOkI_U3HJ5haD8g.FsR4WPFBzJDD-vszA9ESnui3rGq2D28vvUbEn82Yu3Qg.PNG.shr504/스크린샷_2021-05-09_오후_10.04.39.png?type=w966)
# 2.학생 정보 추가
## 구현:메뉴판 2번을 누르면 학생 정보를 생성할 수 있다.
* => 학생이름과 학번을 스캔받아서 정보를 저장하는 코드
> *       int createStudent(Attendance *s){
> *   	char pname[100];
> *   	getchar();
> *   	printf("\n학생 이름은? ");
> *   	fgets(pname, 100, stdin);
> * 	strcpy(s->name, pname);
> *   	rewind(stdin);
> *   	printf("학번은? ");
> *   	scanf("%d", &s->studentno);
> *   	s->attendance = 0;
> * 	s->late = 0;
> * 	printf("=> 추가 성공!\n");    
> * 	return 1;
> *     }
* 결과:
* ![](https://postfiles.pstatic.net/MjAyMTA1MDlfMjAg/MDAxNjIwNTY2MjU4MDU4.z7NiuiLQjAPWH6hsljexg8GjPybjWmQEoXpEMVpMYqkg.fxt0HporNI0yC3D4WPZ_rV2GrDEbs3eZ3r_S5Hr1eXcg.PNG.shr504/스크린샷_2021-05-09_오후_10.17.19.png?type=w966)

# 3.학생 정보 수정
## 구현:메뉴판3번을 누르면 학생 정보가 저장된 정보를 수정할 수 있다.
* => 수정할 이름과 학번을 입력하면 저장된 정보를 수정하는 코드
> *         int updateStudent(Attendance *s){
> *         char rename[100];
> *         getchar();
> *         printf("\n수정할 학생 이름은? ");
> *         fgets(rename, 100, stdin);
> *         rewind(stdin);
> *         strcpy(s->name, rename);
> *         printf("수정할 학번은? ");
> *         scanf("%d", &s->studentno);
> *         printf("=> 수정성공!\n");
> *         return 1;
> * }
* 결과:
* ![](https://postfiles.pstatic.net/MjAyMTA1MDlfMTEy/MDAxNjIwNTY2MzI4NDUx.QNhlRUR-mA316mJLUbTZTA9DiA2BuW4YaGNAUMpiWWcg.utVb3QEr4fqzuFRN7TMrj2EFT-f_vJzEgFHCxCmdjVMg.PNG.shr504/스크린샷_2021-05-09_오후_10.18.31.png?type=w966)
* 
# 4.출석 정보 업데이트
## 구현:메뉴판 4번을 누르면 출석과 지각 정보를 입력할 수 있다.
* => 출석과 지각 정보를 입력하는 코드
> *         int updateAttendance(Attendance *s){
> *         int up;

> *         printf("\n출석? (Yes:1, No:0): ");
> *         scanf("%d", &up);
> *         if(up == 1) s->attendance=s->attendance+1;
> *         else s->late=s->late+1;
> *         printf("=> 출석 확인 완료!\n");
> *         return 1;
> * }
* 결과:
* ![](https://postfiles.pstatic.net/MjAyMTA1MDlfMjA2/MDAxNjIwNTY2MzgyNzk0.gO_Ip6BofW-03iNXn39rSRmUqez0cdHGiTIh2qcIKgEg.zxsTzE9rL_gJcDreb1JCyXUrknaLornPl9BfLHVbmnAg.PNG.shr504/스크린샷_2021-05-09_오후_10.19.23.png?type=w966)
* 
#  5.학생 정보 삭제
## 구현:메뉴판 5번을 누르면 저장된 학생의 정보가 삭제된다. 
* => 입력한 정보가 삭제되는 코드
> *         int deleteStudent(Attendance *s){
> *         s->studentno = -1;
> *         s->attendance = -1;
> *         s->late = -1;
> *         printf("=> 삭제됨!\n");
> *         return 1;
> * }
* 결과: 
* ![](https://postfiles.pstatic.net/MjAyMTA1MDlfMTAx/MDAxNjIwNTY2NDI3MDk1.aLieKnOjEe6-BkmOblPDhzPF-MSipcQ00bvEs9HaRMcg.MOl6F6VHydY0bYBjVxmXRW6_XR1HsVQ-NKaTEk5SPkcg.PNG.shr504/스크린샷_2021-05-09_오후_10.20.15.png?type=w966)