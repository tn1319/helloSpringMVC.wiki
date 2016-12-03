**kr.ac.hansung.controller**

ClassController.java : URL을 맵핑해주고 서비스 객체로부터 값을 받아 모델에 저장한다.
HomeController.java : 홈페이지 URL 맵핑

***
**kr.ac.hansung.dao**

ClassDAO.java : 데이터베이스에 접근하여 SQL문으로 조작할 수 있다.
ClassMapper.java : SQL문을 통해 받아온 결과값을 Classes 클래스로 맵핑시켜준다.

***
**kr.ac.hansung.model**

Classes.java : Classes클래스를 구현. Classes클래스란 교과목 정보를 저장하는 객체이다. getter setter로 값을 저장하고 받아올 수 있다.

***
**kr.ac.hansung.service**

ClassesService.java : DAO를 호출하여 값을 가져온다.
