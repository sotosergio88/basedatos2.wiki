```SQL
-----------------------------------------------------------------------------------------------------
-----------------------------TRANSFERENCIA CUENTA A CUENTA-------------------------------------------
--vista para poder insertar una transferencia cuenta a cuenta (del mismo banco)
create or replace view vista_transfe_cuenta as select tx.fecha, tx.caja_id, tx.cuenta_id, tr.cuentaadscrita, 
tr.monto, tr.saldo, tr.cuentadest_id from transaccion tx join transferencia tr on tr.idtx=tx.idtx;
--disparador que inserta un registro en transaferencia si la cuenta origen tiene saldo suficiente
create or replace trigger transferir_disparador instead of insert on vista_transfe_cuenta
declare
  saldo_cuenta_origen cuenta.saldo%type;
  saldo_cuenta_destino cuenta.saldo%type;
  id_tx transaccion.idtx%type;
begin
  --sacar el saldo de la cuenta de origen
  select c.saldo into saldo_cuenta_origen from cuenta c where c.numcuenta = :new.cuenta_id;
  --si el saldo de la cuenta de origen es mayor que el monto a transferir
  if saldo_cuenta_origen > :new.monto then
    saldo_cuenta_origen := saldo_cuenta_origen - :new.monto;
    --actualizar la cuenta origen
    update cuenta set saldo = saldo_cuenta_origen where numcuenta = :new.cuenta_id;
    --actualizar la cuenta destino
    select c.saldo into saldo_cuenta_destino from cuenta c where c.numcuenta = :new.cuentadest_id;
    saldo_cuenta_destino := saldo_cuenta_destino + :new.monto;
    update cuenta set saldo = saldo_cuenta_destino where numcuenta = :new.cuentadest_id;
    --insertar los registros en transaccion y transferencia
    select transaccion_seq.nextVal into id_tx from dual;
    insert into transaccion values (id_tx, :new.fecha, :new.caja_id, :new.cuenta_id);
    insert into transferencia values (:new.cuentaadscrita, :new.monto, saldo_cuenta_destino, id_tx, :new.cuentadest_id);
  else
    raise_application_error (-20011, 'Fondos insuficientes');
  end if;
end;
---------------------------TRANSFERENCIA CUENTA A CUENTA ADSCRITA--------------------------------------
--vista para insertar transferencia cuenta a cuentaAdscrita (cuenta adscrita de otro banco)
create or replace view vista_transfe_adscrita as select tx.idtx, tx.caja_id, tx.cuenta_id, 
tb.monto, tb.id_cunetadestino from transaccion tx join transfebanco tb on tx.idtx = tb.idtx; 

create or replace trigger transferir_cuenta_adscrita instead of insert on vista_transfe_adscrita
declare
  saldo_cuenta_origen cuenta.saldo%type;
  id_tx transaccion.idtx%type;
  fecha transaccion.fecha%type;
begin
  select c.saldo into saldo_cuenta_origen from cuenta c where c.numcuenta = :new.cuenta_id;
  if saldo_cuenta_origen > :new.monto then
    saldo_cuenta_origen := saldo_cuenta_origen + :new.monto;
    update cuenta set saldo = saldo_cuenta_origen where numcuenta = :new.cuenta_id;
    select transaccion_seq.nextVal into id_tx from dual;
    select sysdate into fecha from dual;
    insert into transaccion values (id_tx, fecha, :new.caja_id, :new.cuenta_id);
    insert into transfebanco values (:new.monto, id_tx, :new.id_cunetadestino);
  else
    raise_application_error (-20011, 'Fondos insuficientes');
  end if;
end;

-----------------------------------------------------------------------------------------
----------------------------------CREAR CIERRE CAJA--------------------------------------
create or replace view vista_cierre_caja as select cc.id from cierrecaja cc;

create or replace
procedure proced_cierre_caja (fechaIni transaccion.fecha%type, 
  fechaFin transaccion.fecha%type, idCaja cajero.id%type, id_turno_emp turnoempleado.id%type)
is
  --cursor para las transacciones de una caja
  cursor cur_transacciones 
    is select tx.idtx, tx.fecha, tx.cuenta_id, cg.monto as m_consg, cs.saldo as s_consul, rt.monto as m_retiro, 
    tb.monto as m_transbanco, tf.monto as m_transfe
    from transaccion tx join transfebanco tb on tx.idtx = tb.idtx join consignacion cg on tx.idtx = cg.idtx join retiro rt on tx.idtx = rt.idtx
    join consultasaldo cs on tx.idtx = cs.idtx join transferencia tf on tx.idtx = tf.idtx
    where tx.caja_id = idCaja and tx.fecha between fechaIni and fechaFin;
  --cursor para los movimientos boveda de una caja
  cursor cur_movboveda is select mb.monto from movboveda mb where mb.caja_id = idCaja and mb.fecha between fechaIni and fechaFin;
  --cursor para los traslados caja de una caja
  cursor cur_trasladoscaja is select tc.monto from trasladocajas tc where tc.cajaor_id = idCaja and tc.fecha between fechaIni and fechaFin;
  --cursor para los pagos a servicios hechos en una caja
  cursor cur_pagosaservicios is select pa.monto from pagosaservicios pa where pa.caja_id = idCaja 
  and pa.fecha between fechaIni and fechaFin;
  
  recaudado cierrecaja.recaudado%type;
  entregado cierrecaja.recaudado%type;
  cant_operaciones cierrecaja.cantoper%type;
  id_cierre cierrecaja.id%type;
begin
  cant_operaciones := 0;
  recaudado := 0;
  entregado := 0;
  
  for t_reg in cur_transacciones loop
    --si el campo de consignacion tiene un valor
    if t_reg.m_consg != null then
      recaudado := recaudado + t_reg.m_consg;
      cant_operaciones := cant_operaciones + 1;
    --si el campo de consulta de saldo tiene un valor
    elsif t_reg.s_consul != null then
      cant_operaciones := cant_operaciones + 1;
    --si el campo de retiron en efectivo tiene valor
    elsif t_reg.m_retiro != null then
      entregado := entregado + t_reg.m_retiro;
      cant_operaciones := cant_operaciones + 1;
    elsif t_reg.m_transbanco != null then 
      entregado := entregado + t_reg.m_transbanco;
      cant_operaciones := cant_operaciones + 1;
    else
      recaudado := recaudado + t_reg.m_transfe;
    end if;
  end loop;
  
  for m_reg in cur_movboveda loop
    entregado := entregado + m_reg.monto;
    cant_operaciones := cant_operaciones + 1;
  end loop;
  
  for t_reg in cur_trasladoscaja loop
    entregado := entregado + t_reg.monto;
    cant_operaciones := cant_operaciones + 1;
  end loop;
  
  for r_pagos in cur_pagosaservicios loop
    recaudado := recaudado + r_pagos.monto;
    cant_operaciones := cant_operaciones + 1;
  end loop;
  
  insert into cierrecaja values (0, cant_operaciones, '',entregado, 0, recaudado, id_turno_emp);  
end;

create or replace
trigger crear_cierre_caja instead of insert on vista_cierre_caja
declare
  --se necesita el usuario en sesion (empleado)
  id_emp empleado.usuario%type;
  /*OJO falta averiguar el turno empleado segun el empleado que esta en sesion*/
  id_turno_emp turnoempleado.id%type;
  hora_ini turno.horainicio%type;
  hora_fin turno.horainicio%type;
  fecha_ini transaccion.fecha%type;
  fecha_fin transaccion.fecha%type;
  id_caja cajero.id%type;
begin

  --1.saber el id del empleado en sesion
  --2.saber la fecha inicial, fecha final e id de caja para sacar las transacciones hechas entre esas fechas
  select max(t.fecha), t.horainicio, t.horafin into fecha_ini, hora_ini, hora_fin from turnoempleado te join turno t 
  on t.id = te.id_turno where te.id_empleado = id_emp;
  /*NOTA: como se le pone a una fecha la hora que se indique (sin sumar ni restar) ?*/
  fecha_fin := fecha_ini; 
  proced_cierre_caja (fecha_ini, fecha_fin, id_caja,id_turno_emp);
  
end;

----------------------------------------------------------------------------------------------------------
--------------------------------MOVIMIENTO CAJA A CAJA----------------------------------------------------
create or replace trigger crear_traslado_cajas before insert on trasladocajas for each row
declare
  saldo_caja cajero.saldo%type;
begin
  select c.saldo into saldo_caja from cajero c where c.id = :new.cajero_id;
  if saldo_caja < :new.monto then
    raise_application_error(-20012, 'El monto que quiere transferir supera el saldo que tiene en la caja');
  end if;
end;

----------------------------------------------------------------------------------------------------------
--------------------------------MOVIMIENTO CAJA A BOVEDA--------------------------------------------------
create or replace trigger crear_traslado_bov before insert on movboveda for each row
declare
  saldo_caja cajero.saldo%type;
begin
  select c.saldo into saldo_caja from cajero c where c.id = :new.caja_id;
  if saldo_caja < :new.monto then
    raise_application_error(-20012, 'El monto que quiere transferir supera el saldo que tiene en la caja');
  end if;
end;

----------------------------------------------------------------------------------------------------------
--------------------------------REGISTRAR CUENTA ADSCRITA-------------------------------------------------
create or replace trigger registrar_cuenta_adscrita before insert on cuentasadscritas for each row
declare
  cursor cur_cuentas is select ca.idcuentaads from cuentasadscritas ca where ca.id_cuenta = :new.id_cuenta;
begin
  for r_cuenta in cur_cuentas loop
    if r_cuenta.idcuentaads = :new.idcuentaads then
      raise_application_error(-20013, 'El numero de cuenta que ingreso ya esta registrado');
    end if;
  end loop;
end;

----------------------------------------------------------------------------------------------------------
--------------------------------PROGRAMAR PAGO AUTOMATICO-------------------------------------------------
create or replace trigger programar_pagos_auto before insert on cuentaservicio for each row
declare
  cursor cur_servicios is select cs.id_servicio from cuentaservicio cs where cs.id_cuenta = :new.id_cuenta;
begin
  for r_servicio in cur_servicios loop
    if r_servicio.id_servicio = :new.id_servicio then
      raise_application_error (-20014, 'El servicio ya esta registrado en esta cuenta');
    end if;
  end loop;
end;

----------------------------------------------------------------------------------------------------------
--------------------------------------SOLICITUD PRODUCTOS-------------------------------------------------
create or replace trigger crear_solicitud_prod before insert on solicitudcredito for each row
declare
  --cursor para listar las solicitudes de credito de un cliente
  cursor cur_solicitudes is select sc.producto_id from solicitudcredito sc where sc.cliente_id = :new.cliente_id and sc.estado = 1;
begin
  for r_sol in cur_solicitudes loop
    if r_sol.producto_id = :new.producto_id then
      raise_application_error (-20014, 'El producto solicitado ya esta pendiente en una solicitud');
    end if;
  end loop;
end;

----------------------------------------------------------------------------------------------------------
--------------------------------------CREAR SUCURSAL FISICA-----------------------------------------------
--vista para insertar una sucursal fisica
create or replace view vista_sucursal_fisica as select s.id, s.nombre, sf.ubicacion, sf.boveda_id 
from sucursal s join sucursalfisica sf on sf.id = s.id;

create or replace
trigger crear_sucursal_fisica instead of insert on vista_sucursal_fisica
declare
  --cursor para listar todas las sucursales fisicas
  cursor cur_sucursales is select s.nombre from sucursal s;
begin
  for r_suc in cur_sucursales loop
    if r_suc.nombre = :new.nombre then
      raise_application_error (-20015, 'El nombre ingresado ya esta asignado a una sucursal');
    end if;
  end loop;
end;

----------------------------------------------------------------------------------------------------------
--------------------------------------AVANCE TARJETA CREDITO----------------------------------------------
create or replace 
trigger hacer_avance_tarjeta before insert on avancet for each row
declare
  saldo_cuenta cuenta.saldo%type;
  id_cuenta cuenta.numcuenta%type;
begin
  select c.cuenta_numcuenta into id_cuenta from credito c where c.id = :new.tarjetac_id;
  select c.saldo into saldo_cuenta from cuenta c where c.numcuenta = id_cuenta;
  if saldo_cuenta < :new.monto then
    raise_application_error(-20011, 'Fondos insuficientes');
  end if;
end;

----------------------------------------------------------------------------------------------------------
---------------------------------------HACER RETIRO EN EFECTIVO-------------------------------------------
--vista para insertar un retiro
create or replace view vista_retiro as select tx.idtx, tx.fecha, tx.caja_id, tx.cuenta_id, r.monto 
from transaccion tx join retiro r on tx.idtx = r.idtx;

create or replace 
trigger crear_retiro instead of insert on vista_retiro
declare
  saldo_cuenta cuenta.saldo%type;
begin
  select c.saldo into saldo_cuenta from cuenta c where c.numcuenta = :new.cuenta_id;
  if saldo_cuenta < :new.monto then
    raise_application_error(-20011, 'Fondos insuficientes');
  else
    insert into transaccion values (:new.idtx, :new.fecha, :new.caja_id, :new.cuenta_id);
    saldo_cuenta := saldo_cuenta - :new.monto;
    insert into retiro values (:new.monto, saldo_cuenta, :new.idtx);
  end if;
end;

----------------------------------------------------------------------------------------------------------
-----------------------------------------REALIZAR CONSIGNACION--------------------------------------------
--vista para insertar una consignacion
create or replace view vista_consignacion as select tx.idtx, tx.fecha, tx.caja_id, tx.cuenta_id, c.monto 
from transaccion tx join consignacion c on tx.idtx = c.idtx;
--disparador que actualiza el saldo de una cuenta despues de una consignacion
create or replace
trigger crear_consignacion instead of insert on vista_consignacion
declare
  saldo_cuenta cuenta.saldo%type;
begin
  select c.saldo into saldo_cuenta from cuenta c where c.numcuenta = :new.cuenta_id;
  saldo_cuenta := saldo_cuenta + :new.monto;
  update cuenta set saldo = saldo_cuenta where numcuenta = :new.cuenta_id;
  insert into transaccion values (:new.idtx, :new.fecha, :new.caja_id, :new.cuenta_id);
  insert into consignacion values (:new.monto, :new.idtx);
end;

----------------------------------------------------------------------------------------------------------
---------------------------REALIZAR PAGO AUTOMATICO A SERVICIO ADSCRITO-----------------------------------
--vista para insertar un pago automatico a un servicio adscrito
create or replace view vista_pagos_automaticos as select tx.idtx, tx.fecha, tx.cuenta_id, pa.monto, pa.id_servicio 
from transaccion tx join pagosautomaticos pa on pa.idtx = tx.idtx;

create or replace
trigger crear_pago_automatico instead of insert on vista_pagos_automaticos
declare
  saldo_cuenta cuenta.saldo%type;
begin
  select c.saldo into saldo_cuenta from cuenta c where c.numcuenta = :new.cuenta_id;
  if saldo_cuenta > :new.monto then
    saldo_cuenta := saldo_cuenta - :new.monto;
    update cuenta set saldo = saldo_cuenta where numcuenta = :new.cuenta_id;
    insert into transaccion values(:new.idtx, :new.fecha, null, :new.cuenta_id);
    insert into pagosautomaticos values(:new.monto, :new.idtx, :new.id_servicio);
  else
    raise_application_error(-20011, 'Fondos insuficientes');
  end if;
end;

----------------------------------------------------------------------------------------------------------
------------------------------------ASIGNAR TURNO EMPLEADO-----------------------------------------------
create or replace
trigger crear_turno_empleado before insert on turnoempleado for each row
declare
  cursor cur_turnos is select te.id_turno from turnoempleado te where te.id_empleado = :new.id_empleado;
begin
  for r_turno in cur_turnos loop
    if r_turno.id_turno = :new.id_turno then
      raise_application_error(-20016,'El empleado ya tiene asignado este turno');
    end if;
  end loop;
end;

----------------------------------OPERACIONES CON FECHAS DEL SISTEMA------------------------------------
select sysdate from dual;
select current_timestamp from dual;
select to_char (sysdate, 'DD/MM/YYYY HH:MI AM') from dual;
--con 'MONTH' se adicionan meses y con 'YEAR' años
select sysdate + numtoyminterval(2,'MONTH') from dual;
--vista para insertar un turno empleado



```