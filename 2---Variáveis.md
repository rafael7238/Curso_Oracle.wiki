# Constantes
SET SERVEROUTPUT ON

DECLARE

    vnumero1 CONSTANT NUMBER(11, 2) := 1200.50;

BEGIN

    dbms_output.put_line(vnumero1);

EXCEPTION

    WHEN OTHERS THEN

        dbms_output.put_line('Erro Oracle: '
                             || sqlcode
                             || sqlerrm);
END;



***


# DataTypes

Long Raw -> Armazenar arquivo, foto. São arquivos binários.

RowId -> Caracter de 18 campos.

Timestamp -> Armazena uma data até 9 dígitos de segundos após o decimal.
		DECLARE
		vData1 TIMESTAMP := SYSTIMESTAMP;

Timestamp com Time Zone -> Armazena a data UTC
		DECLARE
		Vdata1 TIMESTAMP WITH TIME ZONE:= SYSTIMESTAMP;

Timestamp com Local Time Zone -> Time do Client
		Vdata2 TIMESTAMO WITH LOCAL TIME ZONE:= SYSTIMESTAMP;

BINARY_INTEGER => Armazenamento de Dados inteiros, sem casas decimais.
		Vvar1 BINARY_INTEGER:=4;

BINARY_FLOAT -> são opções do Number. 32 bits.

BINARY_DOUBLE -> são opções do Number. 64 bits.

# Bind 
 Variáveis declaradas em ambiente externo ao bloco.

SET SERVEROUTPUT ON

	VARIABLE gmedia NUMBER;

DECLARE

    vnumero1 NUMBER(11,2):=2000;

    vnumero2  NUMBER(11,2):=4000;

BEGIN

    :gmedia:=(vnumero1+vnumero2)/2;

    dbms_output.put_line('valor é: '|| :gmedia);

END;
