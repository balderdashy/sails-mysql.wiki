This adapter uses the node-mysql module as the underlying library for the actual connection to the MySQL database.
node-mysql offers quite a lot of options: https://github.com/felixge/node-mysql#connection-options
An example: `dateStrings` which causes dates and timestamps to be converted into fully parsed JS date objects which is not necessary in many cases.

In waterline / sails you can edit these options directly on the connection object in /config/connections.js:

	module.exports.connections = {

	    // Connection object
	    myMysqlConnection: {
	        adapter: 'sails-mysql',
	        host: 'localhost',
	        user: '[DB user]',
	        password: '[DB password]',
	        database: '[DB name]',
	        **dateStrings: true**
	    }
	}