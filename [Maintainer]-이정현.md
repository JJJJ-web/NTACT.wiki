# 역할

## 기능
- 서버 구축
- REST API 설계 및 구현
  - [카테고리 조회/생성/삭제](https://github.com/coding-Benny/NTACT/tree/dev/server/api/category)
  - [메뉴 조회/생성/삭제](https://github.com/coding-Benny/NTACT/tree/dev/server/api/menu)
    - S3 파일 업로드
  - [주문 상태별 현황 조회](https://github.com/coding-Benny/NTACT/commits/dev/server/api/order)
  - [결제 및 환불 처리, 결제 내역 조회](https://github.com/coding-Benny/NTACT/tree/dev/server/api/payment)
    - [아임포트](https://www.iamport.kr/) 결제 모듈 이용

## 인프라 구축
- AWS EC2, AWS Route 53, AWS Certificate Manager를 이용하여 배포 환경 구축
  - [Node.js 프로젝트 AWS에 올리기 — 인스턴스 생성부터 도메인 등록까지](https://steady-benny.medium.com/how-to-deploy-nodejs-project-to-aws-from-instance-creation-to-domain-registration-f835ffd3806e?source=friends_link&sk=7e5e57bb4865aeaa6f6bd45907c04de2)
- AWS S3 연동하여 파일 업로드

## 규칙
- Git workflow 도입 및 가이드
- ESLint 설정

## 기타 서포트
- Socket.io 공식 문서 번역
- 키워드 제시 등