:orphan:

.. _stop_statement:

********************
STOP_STATEMENT
********************

``STOP_STATEMENT`` stops or aborts an active statement.

Syntax
==========

.. code-block:: sql

	stop_statement_statement ::=
	SELECT STOP_STATEMENT(stmt_id)
	   
	stmt_id ::= bigint

Parameters
============

.. list-table:: 
   :widths: auto
   :header-rows: 1
   
   * - Parameter
     - Description
   * - ``stmt_id``
     - The statement ID to stop


Notes
=====

This utility fails when the caller is neither a superuser nor the role that ran the statement, and
when no running or queued statement has the given ID. A statement that has finished, failed,
or already been stopped no longer counts as running, so stopping it returns an error:

.. code-block:: console

   stop_statement could not find a statement with id 2484923

A statement cannot stop itself.

In a cluster, a statement still waiting in the queue is registered on no worker, so the role that
ran it is read from the queue. A statement that leaves the queue between the check and the stop
is treated as a statement that was not found.

Example
=======

1. Check your server status:

.. code-block:: psql

	SELECT SHOW_SERVER_STATUS();
	service | instanceid | connection_id | serverip      | serverport | database_name | user_name        | clientip      | statementid | statement                                                                                             | statementstarttime  | statementstatus | statementstatusstart
	--------+------------+---------------+---------------+------------+---------------+------------------+---------------+-------------+-------------------------------------------------------------------------------------------------------+---------------------+-----------------+---------------------
	sqream  | sqream_2   |  19           | 192.168.0.111 |       5000 | master        | etl              | 192.168.0.011 |2484923      | SELECT t1.account, t1.msisd from table a t1 join table b t2 on t1.id = t2.id where t1.msid='123123';  | 2022-01-17 16:19:31 | Executing       | 2022-01-17 16:19:32
	sqream  | sqream_1   |  2            | 192.168.1.112 |       5000 | master        | etl              | 192.168.1.112 |2484924      | select show_server_status();                                                                          | 2022-01-17 16:19:39 | Executing       | 2022-01-17 16:19:39
	sqream  | None       |  248          | 192.168.1.112 |       5007 | master        | maintenance_user | 192.168.1.112 |2484665      | select * from  sqream_catalog.tables;                                                                 | 2022-01-17 15:55:01 | In Queue        | 2022-01-17 15:55:02

2. Retrieve stuck statement ID:

.. code-block:: psql

	SELECT SHOW_CONNECTIONS();
	
	ip            | conn_id  | conn_start_time     | stmt_id | stmt_start_time     | stmt                     
	--------------+----------+---------------------+---------+---------------------+-----------------------------------------------------------------------------------------------------
	192.168.0.111 |      19  | 2022-01-17 15:50:05 | 2484923 | 2022-01-17 16:19:31 | SELECT t1.account, t1.msisd from table a t1 join table b t2 on t1.id = t2.id where t1.msid='123123';
	192.168.1.112 |      2   | 2022-01-17 15:50:05 | 2484924 | 2022-01-17 16:19:39 | select show_server_status();                           
	192.168.1.112 |      248 | 2022-01-17 15:50:05 | 2484665 | 2022-01-17 15:55:01 | select * from  sqream_catalog.tables;                                                    

3. Stop stuck query:

.. code-block:: sql

	SELECT STOP_STATEMENT(2484923);

Permissions
=============

The role must either have the ``SUPERUSER`` permission, or be the role that ran the statement it
is stopping.

A role that is neither is refused:

.. code-block:: console

   Only a superuser or the role that ran statement 2484923 can stop it