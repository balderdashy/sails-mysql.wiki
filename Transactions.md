I'm posting how I made transactions work in SailsJS, I'm hoping it can be debated and improved on.
Since transactions aren’t supported in waterline yet, this code can act as a stop gap until they are supported. 

    //i suppose installing module 'mysql' via npm might be a better option,
    //as opposed to using the version bundled with sails-mysql
    var mySqlPath = process.env.PWD + '/node_modules/sails-mysql/node_modules/mysql';
    var mysql = require(mySqlPath);

    //create a connection using a MySQL connection you have already set up in sails
    var sailsMySqlConfig = sails.config.connections.localMySQL;
    var connection = mysql.createConnection({
      host: sailsMySqlConfig.host,
      user: sailsMySqlConfig.user,
      password: sailsMySqlConfig.password,
      database: sailsMySqlConfig.database,
      multipleStatements: true,
    });

    connection.connect();
    connection.query(
      //assume that newId and oldId have been properly validated/sanitized
      'START TRANSACTION;' +
      'UPDATE employees SET id="' + newId + '" where id=' + oldId + ';' +
      'UPDATE remittancelineitems' +
      ' SET employee=' + newId + ', ' +
      ' employeeId='+ newId +
      ' where employee=' + oldId + ';' +
      'UPDATE suspensions SET employee=' + newId + ' where employee=' + oldId + ';'

      , function(err, rows, fields) {
      
        //if theres an error, rollback the transaction
        if (err) {
          connection.query('ROLLBACK;', function(err, rows, fields) {
            if (err) {
              //what else could i do here? at this stage im just assuming that 'ROLLBACK;' worked
              //and praying it never fails
              console.log('there was an error in transaction:', err);
            }
            connection.end();
          })
        
        //if no error, commit the transaction
        } else {
          connection.query('COMMIT;', function(err, rows, fields) {
            if (err) {
              //what else could i do here? at this stage im just assuming that 'COMMIT;' worked
              //and praying it never fails
              console.log('there was an error in transaction:', err);
            }
            connection.end();
          })
        }
    });

