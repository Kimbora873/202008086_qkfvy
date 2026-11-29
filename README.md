/* 202008086 신상민 */

/* 기존에 이미 존재하던 todos 테이블 제거 */

DROP TABLE IF EXISTS `todos`;

/* 새로운 todos 테이블 생성 */

CREATE TABLE `todos` (

	`id` int NOT NULL AUTO_INCREMENT, /* 앞에 정수번호 자동생성 */
	
	`title` varchar(255) NOT NULL, /* 할일 제목(title) 저장 */
	
	`done` tinyint(1) NOT NULL DEFAULT '0', /* 값이 0이면 미완료, 1이면 완료(디폴트값은 0으로 설정) */
	
	`priority` tinyint NOT NULL DEFAULT '2',/* 우선도, 1은 높음 / 2는 보통 / 3은 낮음(디폴트값은 2로 설정) */
	
	`start_date` date DEFAULT NULL, /* 할일의 시작 날짜 저장, 비워둘수 있음 */
	
	`due_date` date DEFAULT NULL, /* 할일의 마감 날짜 저장, 이것도 비워둘수 있음 */
	
	`created_at` timestamp NULL DEFAULT CURRENT_TIMESTAMP, /* 내가 할일을 언제 등록했는지 기록 */
	
	PRIMARY KEY (`id`) /* 앞에 고유번호로 데이터 식별 */
	
)

ENGINE=InnoDB /* MySQL InnoDB 사용 (데이터 저장엔진) */

AUTO_INCREMENT=6 /* 다음 자동증가 번호를 6으로 지정 (할일 갯수가 늘어날수록 바뀜) */

DEFAULT CHARSET=utf8mb4 /* 기본 문자셋을 utf8mb4로 설정 (한글, 영어, 특수문자, 이모지 등 지원)*/

COLLATE=utf8mb4_0900_ai_ci; /* 문자를 비교,정렬 할 떄의 규칙 사용 */
