# 오라클 클라우드 설정 
## 기초설정 + 전자지갑 다운로드
[Oracle 클라우드 설정](https://velog.io/@geesuee/%ED%8C%8C%EC%9D%B4%EC%8D%AC-%EC%B1%97%EB%B4%87-4.-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-DB-%EC%97%B0%EB%8F%99-ymdnv4d8)

## Spring DB 설정
application.properties
```
spring.datasource.driver-class-name=oracle.jdbc.driver.OracleDriver
spring.datasource.url=jdbc:oracle:thin:@DB이름_medium?TNS_ADMIN=지갑폴더경로
spring.datasource.username=유저이름
spring.datasource.password=비밀번호
```
