![timetable](https://github.com/Saon227/CRUD_mini_project/blob/c7fc5d9cf6a8c33911416d6206f2cbc03ed3f355/image/%EC%8B%9C%EA%B0%84%ED%91%9C.jpg)    

# 1. 팀소개 및 주제
안녕하세요 저희는 오픈소스 소프트웨어 실습을 수강 중인 김고은, 박시진입니다.   
저희 팀의 주제는 시간표를 저장하고 불러오고 검색할 수 있는 프로젝트입니다.   
또한 이를 통해 GitHub와 git을 능숙하게 사용할 수 있게 되는 것이 저희 팀의 목표입니다.   

# 2. 설계
## 함수 설계
C (Create) : 수강하는 과목을 추가하는 기능    
R (Read) : 추가된 과목을 조회하는 기능     
U (Update) : 추가된 과목의 내용을 수정하는 기능    
D (Delete) : 추가된 과목을 삭제하는 기능    
list : 저장된 내용 목록을 확인할 수 있는 기능   
Select : 목록 중 원하는 번호를 선택하는 기능   
저장 : 변경된 내용을 파일에 저장하는 기능    
불러오기 : 파일에 저장되어 있는 데이터를 불러오는 기능    
검색(수업) : 수업명으로 검색하는 기능    
검색(교수님) :교수명으로 검색하는 기능    
검색(학점) : 학점으로 검색하는 기능   
## 구조체 설계

    typedef struct {   
        char name[20]; // 수업명    
        char profname[20]; // 교수님 성함   
        float credit; // 학점   
        int period; // 교시   
    } Class;

## 함수 선언

    void listClass(Class *c, int count);
    int selectDataNo(Class *c, int count);
    int addClass(Class *c);
    void readClass(Class c);
    int updateClass(Class *c);
    int deleteClass(Class *c);
    void saveData(Class *c, int count);
    int loadData(Class *c);
    void searchClass(Class *c, int count);
    void searchProf(Class *c, int count);
    void searchCredit(Class *c, int count);

## 파일

    main.c    
    crud.h    
    crud.c    
    manager.h    
    manager.c    
    data.h    
    data.c    

crud 파일 -> crud 함수    
manager 파일 -> list, select, search 함수    
data 파일 -> 파일 저장, 불러오기 함수    

# 3. 팀 멤버
22000050 김고은   
22000274 박시진
## 역할
김고은 -> 구조체 정의, 위키 작성   
박시진 -> 함수 정의, 기능 설명   
함께 -> README 파일 작성, 함수 구현   


