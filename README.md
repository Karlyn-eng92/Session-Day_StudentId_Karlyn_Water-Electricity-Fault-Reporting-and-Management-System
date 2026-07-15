
CREATE TABLE USERS (
    user_id NUMBER PRIMARY KEY,
    full_name VARCHAR2(100) NOT NULL,
    phone VARCHAR2(20) NOT NULL,
    email VARCHAR2(100) UNIQUE,
    address VARCHAR2(150) NOT NULL
);

CREATE TABLE TECHNICIANS (
    technician_id NUMBER PRIMARY KEY,
    full_name VARCHAR2(100) NOT NULL,
    phone VARCHAR2(20) NOT NULL,
    specialization VARCHAR2(20) NOT NULL
        CHECK (specialization IN ('Water','Electricity'))
);

CREATE TABLE FAULTS (
    fault_id NUMBER PRIMARY KEY,
    user_id NUMBER NOT NULL,
    fault_type VARCHAR2(20) NOT NULL
        CHECK (fault_type IN ('Water','Electricity')),
    description VARCHAR2(250) NOT NULL,
    location VARCHAR2(100) NOT NULL,
    report_date DATE DEFAULT SYSDATE,
    status VARCHAR2(20) DEFAULT 'Pending'
        CHECK (status IN ('Pending','In Progress','Resolved')),
    CONSTRAINT fk_fault_user
        FOREIGN KEY (user_id)
        REFERENCES USERS(user_id)
);

CREATE TABLE ASSIGNMENTS (
    assignment_id NUMBER PRIMARY KEY,
    fault_id NUMBER NOT NULL,
    technician_id NUMBER NOT NULL,
    assignment_date DATE DEFAULT SYSDATE,

    CONSTRAINT fk_assignment_fault
        FOREIGN KEY (fault_id)
        REFERENCES FAULTS(fault_id),

    CONSTRAINT fk_assignment_technician
        FOREIGN KEY (technician_id)
        REFERENCES TECHNICIANS(technician_id)
);

CREATE TABLE REPAIRS (
    repair_id NUMBER PRIMARY KEY,
    assignment_id NUMBER NOT NULL,
    repair_date DATE DEFAULT SYSDATE,
    remarks VARCHAR2(250),

    CONSTRAINT fk_repair_assignment
        FOREIGN KEY (assignment_id)
        REFERENCES ASSIGNMENTS(assignment_id)
);

CREATE TABLE ADMIN (
    admin_id NUMBER PRIMARY KEY,
    full_name VARCHAR2(100) NOT NULL,
    phone VARCHAR2(20) NOT NULL,
    email VARCHAR2(100) UNIQUE NOT NULL,
    username VARCHAR2(50) UNIQUE NOT NULL,
    password VARCHAR2(100) NOT NULL
);

DROP TABLE ASSIGNMENTS CASCADE CONSTRAINTS;

CREATE TABLE ASSIGNMENTS (
    assignment_id NUMBER PRIMARY KEY,
    fault_id NUMBER NOT NULL,
    technician_id NUMBER NOT NULL,
    admin_id NUMBER NOT NULL,
    assignment_date DATE DEFAULT SYSDATE,

    CONSTRAINT fk_assignment_fault
        FOREIGN KEY (fault_id)
        REFERENCES FAULTS(fault_id),

    CONSTRAINT fk_assignment_technician
        FOREIGN KEY (technician_id)
        REFERENCES TECHNICIANS(technician_id),

    CONSTRAINT fk_assignment_admin
        FOREIGN KEY (admin_id)
        REFERENCES ADMIN(admin_id)
);

CREATE SEQUENCE users_seq
START WITH 1
INCREMENT BY 1;

CREATE SEQUENCE admin_seq
START WITH 1
INCREMENT BY 1;

CREATE SEQUENCE technician_seq
START WITH 1
INCREMENT BY 1;

CREATE SEQUENCE fault_seq

START WITH 1
INCREMENT BY 1;

CREATE SEQUENCE assignment_seq
START WITH 1
INCREMENT BY 1;

CREATE SEQUENCE repair_seq
START WITH 1
INCREMENT BY 1;

SELECT table_name FROM user_tables;

ALTER TABLE USERS
ADD CONSTRAINT pk_users PRIMARY KEY (user_id);

ALTER TABLE TECHNICIANS
ADD CONSTRAINT pk_technicians PRIMARY KEY (technician_id);

ALTER TABLE FAULTS
ADD CONSTRAINT pk_faults PRIMARY KEY (fault_id);

ALTER TABLE ADMIN
ADD CONSTRAINT pk_admin PRIMARY KEY (admin_id);

SELECT constraint_name, table_name, constraint_type
FROM user_constraints
WHERE constraint_type = 'P';

DESC FAULTS;

DESC USERS;

DESC TECHNICIANS;

ALTER TABLE FAULTS
ADD TECHNICIAN_ID NUMBER;

DESC FAULTS;


ALTER TABLE FAULTS
ADD CONSTRAINT FK_FAULT_TECHNICIAN
FOREIGN KEY (TECHNICIAN_ID)
REFERENCES TECHNICIANS(TECHNICIAN_ID);

SELECT constraint_name, table_name, constraint_type
FROM user_constraints;

SELECT constraint_name, table_name, constraint_type
FROM user_constraints
WHERE table_name = 'FAULTS';

INSERT INTO USERS
VALUES (
    users_seq.NEXTVAL,
    'Karlyn BKL',
    '0780000000',
    'karlynbkl@gmail.com',
    'Kigali'
);

COMMIT;

SELECT * FROM USERS;

SELECT sequence_name 
FROM user_sequences;

NSERT INTO USERS
VALUES (
    users_seq.NEXTVAL,
    'Karlyn BKL',
    '0780000000',
    'karlynbkl@gmail.com',
    'Kigali'
);

COMMIT;

SELECT * FROM USERS;

SELECT COUNT(*) FROM USERS;

INSERT INTO USERS
VALUES (
    users_seq.NEXTVAL,
    'Karlyn BKL',
    '0780000000',
    'karlynbkl@gmail.com',
    'Kigali'
);

COMMIT;

SELECT * FROM USERS;

INSERT INTO TECHNICIANS
VALUES (
    TECHNICIAN_SEQ.NEXTVAL,
    'Jean Pierre',
    '0781111111',
    'Electricity'
);

COMMIT;

SELECT * FROM TECHNICIANS;

INSERT INTO FAULTS
VALUES (
    FAULT_SEQ.NEXTVAL,
    1,
    'Water Leakage',
    'Kigali',
    SYSDATE,
    'Pending',
    1
);

SELECT sequence_name 
FROM user_sequences;

INSERT INTO FAULTS
VALUES (
    FAULT_SEQ.NEXTVAL,
    1,
    'Water Leakage',
    'Kigali',
    SYSDATE,
    'Pending',
   1 
);

DESC FAULTS;

INSERT INTO FAULTS
(
    FAULT_ID,
    USER_ID,
    FAULT_TYPE,
    LOCATION,
    REPORT_DATE,
    STATUS,
    TECHNICIAN_ID
)
VALUES
(
    FAULT_SEQ.NEXTVAL,
    1,
    'Water Leakage',
    'Kigali',
    SYSDATE,
    'Pending',
    1
);

SELECT sequence_name FROM user_sequences;

SELECT column_name 
FROM user_tab_columns
WHERE table_name = 'FAULTS';

SELECT column_name, nullable
FROM user_tab_columns
WHERE table_name = 'FAULTS';

INSERT INTO FAULTS
(
    FAULT_ID,
    USER_ID,
    FAULT_TYPE,
    DESCRIPTION,
    LOCATION,
    REPORT_DATE,
    STATUS,
    TECHNICIAN_ID
)
VALUES
(
    FAULT_SEQ.NEXTVAL,
    1,
    'Water Leakage',
    'Pipe damaged near residential area',
    'Kigali',
    SYSDATE,
    'Pending',
    1
);

SELECT constraint_name, search_condition
FROM user_constraints
WHERE table_name = 'FAULTS'
AND constraint_type = 'C';

INSERT INTO FAULTS
(
    FAULT_ID,
    USER_ID,
    FAULT_TYPE,
    DESCRIPTION,
    LOCATION,
    REPORT_DATE,
    STATUS,
    TECHNICIAN_ID
)
VALUES
(
    FAULT_SEQ.NEXTVAL,
    1,
    'water',
    'Sudden water cut of week already near residential area',
    'Kigali',
    SYSDATE,
    'Pending',
    1
);

SELECT constraint_name, search_condition
FROM user_constraints
WHERE table_name = 'FAULTS'
AND constraint_type = 'C';

SELECT constraint_name, search_condition
FROM user_constraints
WHERE table_name = 'FAULTS'
AND constraint_type = 'C';

SELECT constraint_name, column_name
FROM user_cons_columns
WHERE table_name = 'FAULTS';

DESC FAULTS;

SELECT * FROM TECHNICIANS;

SELECT * FROM USERS;

INSERT INTO FAULTS
(
    FAULT_ID,
    USER_ID,
    FAULT_TYPE,
    DESCRIPTION,
    LOCATION,
    REPORT_DATE,
    STATUS,
    TECHNICIAN_ID
)
VALUES
(
    FAULT_SEQ.NEXTVAL,
    1,
    'water',
    'Leak',
    'Kigali',
    SYSDATE,
    'Pending',
    1
);

SELECT constraint_name, search_condition
FROM user_constraints
WHERE constraint_name = 'SYS_C008241';

INSERT INTO FAULTS
(
    FAULT_ID,
    USER_ID,
    FAULT_TYPE,
    DESCRIPTION,
    LOCATION,
    REPORT_DATE,
    STATUS,
    TECHNICIAN_ID
)
VALUES
(
    FAULT_SEQ.NEXTVAL,
    1,
    'water',
    'Leak',
    'Kigali',
    SYSDATE,
    'Pending',
    1
);

SELECT 'water' FROM dual;

INSERT INTO FAULTS
(
    USER_ID,
    FAULT_TYPE,
    DESCRIPTION,
    LOCATION
)
VALUES
(
    1,
    'water',
    'Leak',
    'Kigali'
);

SELECT USER FROM dual;

SELECT constraint_name, search_condition
FROM user_constraints
WHERE constraint_name = 'SYS_C008241';

SELECT column_name, data_type, data_length
FROM user_tab_columns
WHERE table_name = 'FAULTS';

SELECT trigger_name
FROM user_triggers
WHERE table_name = 'FAULTS';

INSERT INTO FAULTS
(
    USER_ID,
    FAULT_TYPE,
    DESCRIPTION,
    LOCATION,
    STATUS,
    TECHNICIAN_ID
)
VALUES
(
    1,
    'Electricity',
    'Power failure',
    'Kigali',
    'Pending',
    1
);
SELECT column_name, nullable
FROM user_tab_columns
WHERE table_name = 'FAULTS';

INSERT INTO FAULTS
(
    FAULT_ID,
    USER_ID,
    FAULT_TYPE,
    DESCRIPTION,
    LOCATION,
    REPORT_DATE,
    STATUS,
    TECHNICIAN_ID
)
VALUES
(
    FAULT_SEQ.NEXTVAL,
    1,
    'Electricity',
    'Power failure in residential area',
    'Kigali',
    SYSDATE,
    'Pending',
    1
);

COMMIT;

SELECT * FROM FAULTS;

CREATE SEQUENCE user_seq
START WITH 1
INCREMENT BY 1
NOCACHE
NOCYCLE;

CREATE SEQUENCE technician_seq
START WITH 1
INCREMENT BY 1
NOCACHE
NOCYCLE;

SELECT sequence_name
FROM user_sequences;

REATE OR REPLACE TRIGGER trg_user_id
BEFORE INSERT ON USERS
FOR EACH ROW76U
BEGIN
    IF :NEW.USER_ID IS NULL THEN
        :NEW.USER_ID := USER_SEQ.NEXTVAL;
    END IF;
END;
/
DESC USERS;
DESC TECHNICIANS;

DESC FAULTS;

DESC ADMIN;

CREATE OR REPLACE TRIGGER trg_user_id
BEFORE INSERT ON USERS
FOR EACH ROW
BEGIN
    IF :NEW.USER_ID IS NULL THEN
        :NEW.USER_ID := USER_SEQ.NEXTVAL;
    END IF;
END;
/

CREATE OR REPLACE TRIGGER trg_technician_id
BEFORE INSERT ON TECHNICIANS
FOR EACH ROW
BEGIN
    IF :NEW.TECHNICIAN_ID IS NULL THEN
        :NEW.TECHNICIAN_ID := TECHNICIAN_SEQ.NEXTVAL;
    END IF;
END;
/

CREATE OR REPLACE TRIGGER trg_fault_id
BEFORE INSERT ON FAULTS
FOR EACH ROW
BEGIN
    IF :NEW.FAULT_ID IS NULL THEN
        :NEW.FAULT_ID := FAULT_SEQ.NEXTVAL;
    END IF;
END;
/

CREATE OR REPLACE TRIGGER trg_admin_id
BEFORE INSERT ON ADMIN
FOR EACH ROW
BEGIN
    IF :NEW.ADMIN_ID IS NULL THEN
        :NEW.ADMIN_ID := ADMIN_SEQ.NEXTVAL;
    END IF;
END;
/

CREATE OR REPLACE PROCEDURE assign_technician (
    p_fault_id IN NUMBER,
    p_technician_id IN NUMBER
)
AS
BEGIN
    UPDATE FAULTS
    SET TECHNICIAN_ID = p_technician_id,
        STATUS = 'Assigned'
    WHERE FAULT_ID = p_fault_id;

    COMMIT;
END;
/

BEGIN
    assign_technician(1,1);
END;
/

SELECT *
FROM FAULTS;

CREATE OR REPLACE PROCEDURE assign_technician (
    p_fault_id IN NUMBER,
    p_technician_id IN NUMBER
)
AS
BEGIN
    UPDATE FAULTS
    SET TECHNICIAN_ID = p_technician_id,
        STATUS = 'Assigned'
    WHERE FAULT_ID = p_fault_id;

    COMMIT;
END;
/

BEGIN
    assign_technician(1,1);
END;
/

SELECT FAULT_ID, STATUS, TECHNICIAN_ID
FROM FAULTS
WHERE FAULT_ID = 1;

SELECT FAULT_ID
FROM FAULTS;

UPDATE FAULTS
SET STATUS = 'Assigned'
WHERE FAULT_ID = 1;

COMMIT;

SELECT FAULT_ID, STATUS
FROM FAULTS
WHERE FAULT_ID = 1;


SELECT trigger_name, status
FROM user_triggers
WHERE table_name = 'FAULTS';

SELECT FAULT_ID,
       STATUS,
       TECHNICIAN_ID
FROM FAULTS;

UPDATE FAULTS
SET STATUS = 'Assigned'
WHERE FAULT_ID = 1;

COMMIT;

SELECT FAULT_ID,
       STATUS,
       TECHNICIAN_ID
FROM FAULTS;

SELECT DBMS_METADATA.GET_DDL('TABLE','FAULTS')
FROM DUAL;

CREATE OR REPLACE PROCEDURE assign_technician (
    p_fault_id IN NUMBER,
    p_technician_id IN NUMBER
)
AS
BEGIN
    UPDATE FAULTS
    SET TECHNICIAN_ID = p_technician_id,
        STATUS = 'In Progress'
    WHERE FAULT_ID = p_fault_id;

    COMMIT;
END;
/

BEGIN
    assign_technician(1,1);
END;
/


SELECT table_name 
FROM user_tables;

DESC FAULTS;

SELECT fault_id, status
FROM faults;

SELECT * FROM technicians;

SELECT * FROM users;

DESC TECHNICIANS;

ELECT * FROM user_sequences;
SELECT * FROM user_sequences;

INSERT INTO technicians
(technician_id, full_name, phone, specialization)
VALUES
(technician_seq.NEXTVAL, 'Patrick', '0780000001', 'WATER');

INSERT INTO technicians
(technician_id, full_name, phone, specialization)
VALUES
(technician_seq.NEXTVAL, 'Emmanuel', '0780000002', 'ELECTRICITY');

INSERT INTO technicians
(technician_id, full_name, phone, specialization)
VALUES
(technician_seq.NEXTVAL, 'Samuel', '0780000003', 'WATER');

SELECT constraint_name, search_condition
FROM user_constraints
WHERE table_name = 'TECHNICIANS';

INSERT INTO technicians
(technician_id, full_name, phone, specialization)
VALUES
(technician_seq.NEXTVAL, 'Patrick', '0780000001', 'Water');

INSERT INTO technicians
(technician_id, full_name, phone, specialization)
VALUES
(technician_seq.NEXTVAL, 'Emmanuel', '0780000002', 'Electricity');

INSERT INTO technicians
(technician_id, full_name, phone, specialization)
VALUES
(technician_seq.NEXTVAL, 'Samuel', '0780000003', 'Water');

COMMIT;

SELECT * FROM technicians;

DELETE FROM technicians
WHERE full_name = 'Jean-Pierre'
AND technician_id <> 1;

COMMIT;

SELECT technician_id, full_name, phone, specialization
FROM technicians;

DELETE FROM technicians
WHERE full_name = 'Jean Pierre'
AND technician_id <> (SELECT MIN(technician_id)
                      FROM technicians
                      WHERE full_name = 'Jean Pierre');

COMMIT;

SELECT * FROM technicians;

SELECT * FROM faults;

DESC FAULTS;
DESC faults;

ALTER TABLE FAULTS
ADD description VARCHAR2(100);

SELECT column_name
FROM user_tab_columns
WHERE table_name = 'FAULTS';

SELECT fault_id, description, location, fault_type, status, technician_id
FROM faults;

SELECT fault_id, description, location, fault_type, status, technician_id
FROM faults;

UPDATE faults
SET description = 'Water leakage from damaged pipe'
WHERE fault_id = 2;

UPDATE faults
SET description = 'Electricity outage affecting several houses'
WHERE fault_id = 3;

UPDATE faults
SET description = 'Water supply interruption in residential area'
WHERE fault_id = 4;

COMMIT;

SELECT column_name
FROM user_tab_columns
WHERE table_name = 'FAULTS';

SELECT fault_id, description
FROM faults;

UPDATE faults
SET description = 'Water leakage from damaged pipe'
WHERE fault_id = 26;

UPDATE faults
SET description = 'Electricity outage affecting several houses'
WHERE fault_id = 46;

UPDATE faults
SET description = 'Water supply interruption in residential area'
WHERE fault_id = 67;

COMMIT;

SELECT fault_id, description
FROM faults;

DELETE FROM faults
WHERE fault_id = 68;

COMMIT;

SELECT fault_id, description
FROM faults;

SELECT fault_id, description, technician_id, status
FROM faults;

SELECT technician_id, full_name, specialization
FROM technicians;

UPDATE faults
SET technician_id = 1
WHERE fault_id = 7;

UPDATE faults
SET technician_id = 85
WHERE fault_id = 26;

UPDATE faults
SET technician_id = 84
WHERE fault_id = 46;

UPDATE faults
SET technician_id = 83
WHERE fault_id = 67;

COMMIT;

SELECT fault_id, description, technician_id
FROM faults;

UPDATE faults
SET technician_id = 83
WHERE fault_id = 26;

UPDATE faults
SET technician_id = 84
WHERE fault_id = 46;

UPDATE faults
SET technician_id = 85
WHERE fault_id = 67;

COMMIT;

SELECT fault_id, description, technician_id
FROM faults;

SELECT 
    f.fault_id,
    f.description,
    f.status,
    t.full_name AS technician_name
FROM faults f
JOIN technicians t
ON f.technician_id = t.technician_id;

UPDATE faults
SET status = 'In Progress'
WHERE fault_id = 7;

UPDATE faults
SET status = 'Pending'
WHERE fault_id = 26;

UPDATE faults
SET status = 'Resolved'
WHERE fault_id = 46;

UPDATE faults
SET status = 'In Progress'
WHERE fault_id = 67;


SELECT fault_id, description, status, technician_id
FROM faults;

SELECT 
    f.fault_id,
    f.description,
    f.status,
    t.full_name AS technician
FROM faults f
JOIN technicians t
ON f.technician_id = t.technician_id;

CREATE OR REPLACE PROCEDURE assign_fault(
    p_fault_id NUMBER,
    p_technician_id NUMBER
)
IS
BEGIN
    UPDATE faults
    SET technician_id = p_technician_id,
        status = 'In Progress'
    WHERE fault_id = p_fault_id;

    COMMIT;

    DBMS_OUTPUT.PUT_LINE('Fault assigned successfully');
END;
/

SET SERVEROUTPUT ON;

BEGIN
    assign_fault(26, 83);
END;
/

CREATE OR REPLACE PROCEDURE update_fault_status(
    p_fault_id NUMBER,
    p_status VARCHAR2
)
IS
BEGIN
    UPDATE faults
    SET status = p_status
    WHERE fault_id = p_fault_id;

    COMMIT;

    DBMS_OUTPUT.PUT_LINE('Status updated successfully');
END;
/


SELECT fault_id, status, technician_id
FROM faults;

CREATE OR REPLACE FUNCTION get_fault_count(
    p_status VARCHAR2
)
RETURN NUMBER
IS
    v_count NUMBER;
BEGIN
    SELECT COUNT(*)
    INTO v_count
    FROM faults
    WHERE status = p_status;

    RETURN v_count;
END;
/

SET SERVEROUTPUT ON;

BEGIN
    DBMS_OUTPUT.PUT_LINE(
        'Pending faults: ' || get_fault_count('Pending')
    );
END;
/

CREATE OR REPLACE FUNCTION get_technician_faults(
    p_technician_id NUMBER
)
RETURN NUMBER
IS
    v_total NUMBER;
BEGIN
    SELECT COUNT(*)
    INTO v_total
    FROM faults
    WHERE technician_id = p_technician_id;

    RETURN v_total;
END;
/

BEGIN
    DBMS_OUTPUT.PUT_LINE(
        'Technician faults: ' || get_technician_faults(83)
    );
END;
/

SET SERVEROUTPUT ON;

BEGIN
    DBMS_OUTPUT.PUT_LINE(
        'Technician faults: ' || get_technician_faults(83)
    );
END;
/

CREATE OR REPLACE TRIGGER trg_check_fault_status
BEFORE INSERT OR UPDATE OF status ON faults
FOR EACH ROW
BEGIN
    IF :NEW.status NOT IN ('Pending', 'In Progress', 'Resolved') THEN
        RAISE_APPLICATION_ERROR(
            -20001,
            'Invalid fault status'
        );
    END IF;
END;
/

UPDATE faults
SET status = 'Resolved'
WHERE fault_id = 7;

CREATE TABLE fault_audit (
    audit_id NUMBER,
    fault_id NUMBER,
    old_status VARCHAR2(20),
    new_status VARCHAR2(20),
    change_date DATE
);

CREATE SEQUENCE audit_seq
START WITH 1
INCREMENT BY 1;

CREATE OR REPLACE TRIGGER trg_fault_audit
AFTER UPDATE OF status ON faults
FOR EACH ROW
BEGIN
    INSERT INTO fault_audit
    VALUES (
        audit_seq.NEXTVAL,
        :OLD.fault_id,
        :OLD.status,
        :NEW.status,
        SYSDATE
    );
END;
/

UPDATE faults
SET status = 'Resolved'
WHERE fault_id = 7;

COMMIT;

SELECT * FROM fault_audit;

UPDATE faults
SET status = 'In Progress'
WHERE fault_id = 7;


UPDATE faults
SET status = 'Resolved'
WHERE fault_id = 7;

COMMIT;

SELECT * FROM fault_audit;

DELETE FROM fault_audit;

COMMIT;

UPDATE faults
SET status = 'In Progress'
WHERE fault_id = 7;

COMMIT;

UPDATE faults
SET status = 'Resolved'
WHERE fault_id = 7;

COMMIT;

SELECT * FROM fault_audit;

DELETE FROM fault_audit;

COMMIT;

UPDATE faults
SET status = 'In Progress'
WHERE fault_id = 7;

COMMIT;

UPDATE faults
SET status = 'Resolved'
WHERE fault_id = 7;

COMMIT;
SELECT * FROM fault_audit;
DELETE FROM fault_audit;
COMMIT;

UPDATE faults
SET status = 'In Progress'
WHERE fault_id = 7;

COMMIT;

UPDATE faults
SET status = 'Resolved'
WHERE fault_id = 7;

COMMIT;

SELECT * FROM fault_audit;

UPDATE faults
SET status = 'In Progress'
WHERE fault_id = 7;

COMMIT;

UPDATE faults
SET status = 'Resolved'
WHERE fault_id = 7;

COMMIT;

SELECT * FROM fault_audit;
