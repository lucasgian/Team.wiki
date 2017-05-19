# Team - Pojeto Teste

## Primeiro Passo -- instalação

* Clonando o Repositório Team
	— o comando necessário é git clone.

## Segundo Passo -- Criar e configurar banco

* Usando o banco postgres   
	-- crie um banco postgres  
		— o comando necessário é createdb "name_database".

	-- crie as tabelas necessaria para a aplicação Team (team, users, roles)  
		— o comando necessário é:

			---Tabela team--- 
			CREATE TABLE team
			(
			  id serial NOT NULL,
			  name character varying(64) NOT NULL,
			  in_name character varying(3) NOT NULL,
			  country character varying(64) NOT NULL,
			  CONSTRAINT team_pkey PRIMARY KEY (id)
			);

			---Tabela users---
			CREATE TABLE users
			(
			  id serial NOT NULL,
			  role_id integer NOT NULL,
			  name character varying(255) NOT NULL,
			  email character varying(255) NOT NULL,
			  password character varying(60) NOT NULL,
			  created timestamp without time zone,
			  modified timestamp without time zone,
			  CONSTRAINT users_pkey PRIMARY KEY (id)
			)

			---Tabela roles---
			CREATE TABLE roles
			(
			  id serial NOT NULL,
			  name character varying(255) NOT NULL,
			  created timestamp without time zone,
			  CONSTRAINT roles_pkey PRIMARY KEY (id)
			)

## Terceiro Passo -- Configure o arquivo config/app.php  
	-- Apartir da linha 220.   
			Altere se necessario os valores de:  
				'username' => 'gian',
		        'password' => 'mudar!@#123',
		        'database' => 'PGT'


			'Datasources' => [
		        'default' => [
		            'className' => 'Cake\Database\Connection',
		            'driver' => 'Cake\Database\Driver\Postgres',
		            'persistent' => false,
		            'host' => 'localhost',
		            /**
		             * CakePHP will use the default DB port based on the driver selected
		             * MySQL on MAMP uses port 8889, MAMP users will want to uncomment
		             * the following line and set the port accordingly
		             */
		            //'port' => 'non_standard_port_number',
		            'username' => 'gian',
		            'password' => 'mudar!@#123',
		            'database' => 'PGT',
		            'encoding' => 'utf8',
		            'timezone' => 'UTC',
		            'flags' => [],
		            'cacheMetadata' => true,
		            'log' => false,