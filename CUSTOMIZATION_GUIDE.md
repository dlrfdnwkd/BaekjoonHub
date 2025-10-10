# 🧩 Customizing Guide

본 문서는 **BaekjoonHub** 프로젝트의 `Programmers` 스크립트 관련 커스터마이징 내역을 정리한 가이드입니다.  
아래의 항목들은 직접 수정한 코드 포인트와 그 목적을 중심으로 기술되어 있습니다.

---

## 1. 레포지토리 경로 및 커밋 메시지 수정

**파일 경로:**  
`BaekjoonHub-master/scripts/programmers/parsing.js`

**수정 함수 및 위치:**  
- `{makeData}` → (Line 46)  
- `directory` 수정 → (Line 52)  
- `message` 수정 → (Lines 54–56)

**수정 목적:**  
- 업로드 대상 디렉토리 구조를 프로젝트 요구사항에 맞게 조정  
- 자동 커밋 메시지 포맷을 변경하여 레포지토리 내 일관성 확보

---

## 2. 채우기 문제 파싱 로직 추가

**파일 경로:**  
`BaekjoonHub-master/scripts/programmers/parsing.js`

**수정 함수 및 위치:**  
- `{parseData}` → (Line 14)  
- `codeElement` 추가 → (Lines 27–30)  
- `code` 값 초기화 로직 추가 → (Line 31)

**수정 목적:**  
- 프로그래머스의 “채우기형 문제” 유형 대응  
- 코드 블록이 존재하지 않는 문제를 정상적으로 파싱하도록 개선  
- `codeElement` 기반으로 문제 데이터를 안정적으로 추출 가능하게 함

---

## 3. 로그 레벨 수정 (Info → Debug)

**파일 경로:**  
`BaekjoonHub-master/scripts/programmers/programmers.js`

**수정 함수 및 위치:**  
- `{debug}` → (Line 2)

**수정 목적:**  
- 불필요한 로그 노이즈를 줄이고, 개발 단계에서만 상세 로그 확인 가능하도록 변경  
- 운영 환경에서는 기본 로그만 출력되도록 설정

---

## 4. 프로그래머스 문제 최신화

**파일 경로:**  
`BaekjoonHub-master/scripts/programmers/variables.js`

**수정 내용:**  
- 문제 목록 업데이트 또는 신규 문제 추가

**수정 목적:**  
- 프로그래머스 최신 문제 구조 및 ID 체계 반영  

---