```SQL

create table trabajador(id_trabajador integer,
                        nombre varchar2(50),
                        tiempo_laborado integer,
                        sueldo_base Float,
constraint pk_id_trabajador primary key (id_trabajador));

create table nominaa(id_nominaa integer,
                     id_trabajador integer,
                     horas_trabajadas integer,
                     saldo Float,
constraint fk1_id_trabajador foreign key (id_trabajador) references trabajador(id_trabajador));



drop table trabajador;--en caso de error y prueba
drop table nominaa;--en caso de error y prueba

insert into trabajador values(1, 'juan',7000,7);
insert into nominaa(id_nominaa,id_trabajador) values(1,1);

select * from nominaa;
select * from trabajador;

--este disparador es para que le sume saldo a la nomina
create or replace trigger actualiza_saldoo before update on nominaa for each row
begin
:new.saldo:=:new.saldo+:old.saldo;
:new.saldo:=:new.saldo-:old.saldo;
end;
/
--este disparador es para que le reste saldo al saldo
create or replace trigger actualizar_saldoo before update on nominaa for each row
begin
:new.saldo:=:new.saldo+:old.saldo;
:new.saldo:=:new.saldo-:old.saldo;
if :new.saldo<0 then
raise_application_error(-20001,'Lo siento tienes saldo insuficiente'); 
end if;
end;
/
--para que le agregue un poco mas de saldo al vato.
update nominaa set saldo=7000 where id_nominaa=1;
--para que le reste saldo al vato.
update nominaa set saldo=-5500 where id_nominaa=1;
select * from NOMINAA;


create or replace trigger disparador_horas after update on nominaa for each row
declare 
x=1000;
begin
if:new.horas_trabajas < 7 then
raise_application_error(-20001,'Lo siento no trabajaste duro');

:x*:new.horas_trabajadas=:new.saldo
insert into nominaa where id_trabajador=(1);
end if;
end;
/

-- DE AQUI PARA ABAJO ES PARA PRACTICAR PARA EL EXAMEN DE BASE DE DATOS 2 QUE TENGO EL DIA DE MAÑANA--------
--------------DE AQUÍ PA´ ABAJO-------------------
CREATE TABLE BLOCKBUSTER(ID_BLOCKBUSTER INTEGER,
                         DIRECCION VARCHAR2(50),
                         TELEFONO INTEGER,
CONSTRAINT PK_ID_BLOCKBUSTER PRIMARY KEY (ID_BLOCKBUSTER));
			
CREATE TABLE PELICULA(ID_PELICULA INTEGER,
        		          NOMBRE VARCHAR2(50),
                      CANT_DISP INTEGER,
                      PRECIO_RENT FLOAT,
                      SINOPSIS VARCHAR2(50),
CONSTRAINT PK_ID_PELICULA PRIMARY KEY(ID_PELICULA));

CREATE TABLE BLOCKBUSTER_MENORES(ID_MENOR INTEGER,
                                  NOMBRE VARCHAR2(50),
                                  EDAD INTEGER,
                                  DIRECCION VARCHAR(50),
                                  TELEFONO INTEGER,
CONSTRAINT PK_ID_MENOR PRIMARY KEY (ID_MENOR));

SELECT * FROM BLOCKBUSTER_MENORES;

CREATE TABLE USUARIOS_BLOCKBUSTER(ID_USUARIO INTEGER,
                                  NOMBRE VARCHAR2(50),
                                  EDAD INTEGER,
                                  DIRECCION VARCHAR(50),
                                  TELEFONO INTEGER,
CONSTRAINT PK_ID_USUARIO PRIMARY KEY (ID_USUARIO));

CREATE TABLE RENTA(ID_RENTA INTEGER,
                   UID_USUARIO INTEGER,
                   BID_BLOCKBUSTER INTEGER,
                   PID_PELICULA INTEGER,
                   MID_MULTA INTEGER,
CONSTRAINT PK_ID_RENTA PRIMARY KEY (ID_RENTA),
CONSTRAINT FK1_UID_USUARIO FOREIGN KEY (UID_USUARIO) REFERENCES USUARIOS_BLOCKBUSTER(ID_USUARIO),
CONSTRAINT FK2_BID_BLOCKBUSTER FOREIGN KEY (BID_BLOCKBUSTER) REFERENCES BLOCKBUSTER(ID_BLOCKBUSTER), 		    
CONSTRAINT FK3_PID_PELICULA FOREIGN KEY (PID_PELICULA) REFERENCES PELICULA(ID_PELICULA),
CONSTRAINT FK4_MID_MULTA FOREIGN KEY (MID_MULTA) REFERENCES MULTA(ID_MULTA));


CREATE TABLE MULTA(ID_MULTA INTEGER,
                   MONTO FLOAT,
                   UID_USUARIO INTEGER,
CONSTRAINT PK_ID_MULTA PRIMARY KEY (ID_MULTA),
CONSTRAINT FK_UID_USUARIO FOREIGN KEY (UID_USUARIO) REFERENCES USUARIOS_BLOCKBUSTER(ID_USUARIO));

INSERT INTO BLOCKBUSTER VALUES(1, 'ECATEPEC DE MORELOS',5544997979);
INSERT INTO PELICULA VALUES(1, 'EL SEÑOR DE LOS ANILLOS',10,60,'TODOS LUCHAN POR UN ANILLO');
INSERT INTO USUARIOS_BLOCKBUSTER VALUES(1, 'PANCHO PANTERAS',27,'JARDICES DE CERRO GORDO',5544558798);
INSERT INTO USUARIOS_BLOCKBUSTER VALUES(2, 'PANCHO CONTRERAS',25,'TECAMAC',5544558799);

SELECT * FROM BLOCKBUSTER;
SELECT * FROM PELICULA;
SELECT * FROM USUARIOS_BLOCKBUSTER;

--HASTA AQUI SE CREO LAS TABLAS Y SE LES INSERTO ALGO PARA QUE FUNCIONEN
--CON LOS SIGUIENTES DISPARADORES Y SECUENCIAS ETC


CREATE SEQUENCE SEC_RENTA
START WITH 1
INCREMENT BY 1
NOMAXVALUE;		     
		    
CREATE OR REPLACE PROCEDURE GUARDAR_RENTA(MY_ID_RENTA OUT INTEGER,
                                          MY_UID_USUARIO IN INTEGER,
                                          MY_BID_BLOCKBUSTER IN INTEGER,
                                          MY_PID_PELICULA IN INTEGER)
AS
BEGIN 
IF MY_ID_RENTA>10000 THEN
RAISE_APPLICATION_ERROR(-20001,'LO SIENTO YA NO TENGO PELICULAS DISPONIBLES');
END IF;
SELECT SEC_RENTA.NEXTVAL INTO MY_ID_RENTA FROM DUAL;
INSERT INTO RENTA VALUES(MY_ID_RENTA, MY_UID_USUARIO, MY_BID_BLOCKBUSTER, MY_PID_PELICULA);
END;
/
DECLARE
IDENTIFICADOR INTEGER;
BEGIN 
GUARDAR_RENTA(IDENTIFICADOR, 2, 1, 1);
END;
/
SELECT * FROM RENTA;
--ESTE DISPARADOR SOLO FUNCIONA CUANDO LLEGUE A 10001 PRESTAMOS YA NO DEJARA PRESTAR MAS 

CREATE OR REPLACE TRIGGER RESPALDO_BLOCKBUSTER AFTER INSERT ON USUARIOS_BLOCKBUSTER FOR EACH ROW
BEGIN
IF :NEW.EDAD<18 THEN
RAISE_APPLICATION_ERROR(-20001,'LO SIENTO, NO PUEDES RENTAR TE FALTA EDAD');
INSERT INTO BLOCKBUSTER_MENORES VALUES(:NEW.ID_USUARIO, :NEW.NOMBRE, :NEW.EDAD, :NEW.DIRECCION, :NEW.TELEFONO);
ELSE
IF :NEW.EDAD>=18 THEN
INSERT INTO USUARIOS_BLOCKBUSTER VALUES(:NEW.ID_USUARIO, :NEW.NOMBRE, :NEW.EDAD, :NEW.DIRECCION, :NEW.TELEFONO);
END IF;
END IF;
END;
/          
INSERT INTO  USUARIOS_BLOCKBUSTER VALUES(6, 'PACO TICO', 19,'NARANJADA DE LIMON',5577878997);
SELECT * FROM USUARIOS_BLOCKBUSTER;
SELECT * FROM BLOCKBUSTER_MENORES;
--ESTE DISPARADOR SE ACTIVARA CUANDO UN MENOR QUIERA RENTAR 
--SI ES MENOR SE GUARDARA EN UNA TABLA DE MENORES
--SI ES MAYOR SE GUARDARA EN UNA TABLA DE USUARIOS


-- AQUI VOY A PONER UNO DE FECHA DE DEVOLCION-------------
CREATE TRIGGER UPD_MONTO BEFORE UPDATE ON MULTA FOR EACH ROW
BEGIN
IF :NEW.MONTO < 0 THEN
SET :NEW.MONTO = 0;
ELSE
IF NEW.MONTO > 100 THEN
SET NEW.MONTO = 100;
END IF;
END IF;
END;
/
--AQUÍ TERMINA EL FECHA DE DEVOLUCIÓN-----------

create trigger DIS_PELICULAS_ACTUALIZAR on PELICULAS for update
as
RAISE_APPLICATION_ERROR(-20001,'Los datos de la tabla "libros" no pueden modificarse', 10, 1)
rollback transaction
--ESTE PARA VER QUE PEDO-----
--AQUI UN DISPARADOR PARA CUANDO TENGA MENOS LIBROS DE LOS QUE RENTE------
create trigger DIS_RENTAS_INSERTAR on RENTAS for insert
  as
   declare @stock int
   select @stock= CANT_DISP from PELICULA
		 join inserted
		 on inserted.ID_PELICULA=PELICULA.ID_PELICULA
		 where PELICULA.ID_PELICULA=inserted.ID_PELICULA
  if (@stock>=(select CANT_DISP from inserted))
    update PELICULA set stock=stock-inserted.CANT_DISP
     from PELICULA
     join inserted
     on inserted.ID_PELICULA=PELICULA.ID_PELICULA
     where ID_PELICULA=inserted.ID_PELICULA
  else
  begin
RAISE_APPLICATION_ERROR(-20001,'HAY MENOS PELICULAS EN STOCK DE LOS SOLICITADOS PARA LA RENTA')
    rollback transaction
  end
  
  --AQUÍ TERMINA EL DISPARADOR DE LOS VIDEOS RENTADOS----
  

```