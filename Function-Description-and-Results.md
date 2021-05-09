## 함수 설명

+ int Menu();    
-> 실행시키고 싶은 메뉴를 골라 그 번호를 return하는 기능  
      
+ void listClass(Class *c, int count);    
-> readClass를 불러 저장된 내용 목록을 확인할 수 있는 기능      
       
+ int selectDataNo(Class *c, int count);    
-> 목록 중 원하는 번호를 선택하는 기능      
      
+ int addClass(Class *c);    
-> 수강하는 과목을 추가하는 기능      
      
+ void readClass(Class c);    
-> 정해진 내용 목록을 확인할 수 있는 기능       
      
+ int updateClass(Class *c);    
-> 추가된 과목의 내용을 수정하는 기능      
      
+ int deleteClass(Class *c);    
-> 추가된 과목을 삭제하는 기능      
      
+ void saveData(Class *c, int count);    
-> 변경된 내용을 파일에 저장하는 기능      
      
+ int loadData(Class *c);    
-> 파일에 저장되어 있는 데이터를 불러오는 기능      
      
+ void searchClass(Class *c, int count);    
-> 수업명으로 검색하는 기능      
      
+ void searchProf(Class *c, int count);    
-> 교수명으로 검색하는 기능      
      
+ void searchCredit(Class *c, int count);    
-> 학점으로 검색하는 기능    


## 실행 결과

Menu()    
![Menu()](https://github.com/Saon227/CRUD_mini_project/blob/aa5e66e8cdb2cbed4b923cd8448274ea86e5c19a/screenshots/Menu.jpg)    
    
addClass()    
![addClass()](https://github.com/Saon227/CRUD_mini_project/blob/aa5e66e8cdb2cbed4b923cd8448274ea86e5c19a/screenshots/addClass.jpg)    
    
readClass()/listClass()    
![readClass()/listClass()](https://github.com/Saon227/CRUD_mini_project/blob/aa5e66e8cdb2cbed4b923cd8448274ea86e5c19a/screenshots/readClass,%20listClass.jpg)    
    
updateClass()    
![updateClass()](https://github.com/Saon227/CRUD_mini_project/blob/aa5e66e8cdb2cbed4b923cd8448274ea86e5c19a/screenshots/updateClass.jpg)    
    
deleteClass()    
![deleteClass()](https://github.com/Saon227/CRUD_mini_project/blob/aa5e66e8cdb2cbed4b923cd8448274ea86e5c19a/screenshots/deleteClass.jpg)     
 