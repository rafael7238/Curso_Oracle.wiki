#Aqui vai inserir um registro. Salva o ponto de restauração. Faz um Update. Porém, tudo que foi feito entre o ponto de restauração até o momento, será dado RollBack. O Commit apenas considerará o Insert
 

BEGIN
  		  
               INSERT INTO EMPLOYEES (XXXXX) VALUES (XXXXX); 
   
 		   SAVEPOINT INSERTOK;    

    		   UPDATE employees set salary=5000 where job_id='IT_PROG' ;

       		   ROLLBACK TO INSERTOK;

        		  COMMIT;

END;
