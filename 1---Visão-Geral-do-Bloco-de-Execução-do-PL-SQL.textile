SET SERVEROUTPUT ON

DECLARE
    vteste NUMBER;
    vtexto VARCHAR2(32767) := 'Seja bem vindo ao PL/SQL';
BEGIN
    dbms_output.put_line(vtexto);
    vteste := vtexto;
EXCEPTION
    WHEN OTHERS THEN
        dbms_output.put_line('Erro Oracle: Código: ' || sqlcode|| ' Descrição do Erro: '     || sqlerrm         );
END;