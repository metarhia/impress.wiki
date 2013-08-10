Methods: queryRow, queryValue, queryArray, queryHash, queryKeyValue, count.

```js
module.exports = {

	// Startup: pre-initializing procedures
	startup: {
		config: "local", // default is "local"
		// or you can specify URL to load config from (to be implemented)
		check:  "http://localhost/" // to prevent secondary startup at early steps
		// if we can get this page it means that another copy is running
	},

	// Plugins to be loaded using require by Impress
	plugins: {
		require: [
			"db",             // database drivers container
			"db.schema",      // database schema validation and compilation
			"db.mongodb",     // MongoDB drivers
			"db.memcached",   // Memcached drivers
			"db.mysql",       // MySQL drivers
			"db.mysql.introspection", // Introspection helper for MySQL
			"impress.mail",   // nodemailer wrapper
			"impress.geoip",  // geoip-lite wrapper
			"impress.uglify"  // uglify-js wrapper
		]
	},

	// Databases including persistent session storage and application specific
	databases: {
		// Session storage
		impress: {
			url: "mongodb://localhost:27017/impress", // MongoDB connection string
			collections: ["sessions", "users"] // Collections to be used
		},

		// MySQL test connection
		test: {
			url: "mysql://user:pass@localhost/testdb", // connection string
			tables: []                                 // to be implemented
		}
	},

	// Sessions configuration
	session: {
		anonymous:  true,      // Allow anonymous sessions 
		// client should request /api/auth/anonymous to generate SID
		cookie:     "SID",     // Session cookie name
		characters: "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789",
		// Possible characters for SID
		length:     64,        // SID length in bytes
		persist:    true,      // Store sessions in persistent database
		database:   "impress"  // Database connection name to store sessions
		// as of now, database should be MongoDB (session persistence provider for other dbms to be implemented)
	},

	// Server log files
	log: {
		access: "access.log", // filename or false
		error:  "error.log",  // filename or false
	},

	// Mail configuration, see https://github.com/andris9/Nodemailer#setting-up-a-transport-method
	mail: {
		enabled: false, // enable or disable smtp transport
		robot: "Robot name <robotname@gmail.com>",
		options: {
		    service: "Gmail",
		    auth: {
		        user: "username@gmail.com",
		        pass: "password"
		    }
		}
	},

	uglify: {
		minify: false // use uglify for client JavaScript minification when sending over HTTP
	},

	// Cluster configuration
	cluster: {
		name:     "C1",   // Server name to identify it in loadbalancing infrastructure
		cookie:   "node", // Cookie name or false to set when session starts
			// value e.g. "C1"+"N1" to be used for loadbalancer request multiplexer
		strategy: "multiple",
			// "single" - one process (no master and workers) for development or debug
			// "specialization" - multiple processes, to be used with external loadbalancer
			//     one master and different workers for each server
			//     master will not listen ports, just rerun dead workers
			// "multiple" - multiple processes, simple loadbalancing if we have no external one
			//     one master and identical workers with no sticky
			//     master will listen ports and pass requests to random worker
			// "sticky" - multiple processes, IP sticky loadbalancing if we have no external one
			//     one master and multiple workers with sticky by IP
			//     master will listen ports and pass to workers with IP sticky partitioning
			//
		workers:  impress.os.cpus().length, // workers count
			// e.g. impress.os.cpus().length-1 or just number
		nagle: false, // Nagle algorithm
		gc:    "no"   // garbage collector period
			// "no" for none or "1h" for 1 hour or "10m" for 10 minutes period
	},

	// Bind named servers on address and port
	servers: {
		www: {
			protocol:  "http", // protocol "http" or "https" 
				// for https need server.key and server.cer files
			address:   "127.0.0.1", // IP interface to be bind to
			port:      80, // IP port to be bind to
			static:    ["/css/*", "/images/*", "/js/*", "/favicon.ico", "/index.html"],
				// static definitions using wildcard "*"
			process:   "/sites/[host]",  // execute JavaScript from specified directory
			hosts:     ["localhost"]     // virtual hosts for this server (see hosts definitions below)
		},
		static: {
			protocol:  "http",
			address:   "127.0.0.1",
			port:      81,
			static:    ["/css/*", "/images/*", "/js/*", "/favicon.ico", "/index.html"],
			process:   "/sites/[host]",
			hosts:     ["localhost"]
		},
	},

	// Virtual hosts
	hosts: {
		localhost: { // host name (see servers.www.host or servers.static.host)
			name:    "*", // domain name wildcard
			static:  ["/css/*", "/images/*", "/js/*", "/favicon.*"], // override static
			process: "/sites/localhost" // override root folder for processing
		}
	},

	// Forwarding routing rules
	routes: {
		api: {
			url: "/api/(name1|name2|name3)/(.*)", // parse url
				// using "()" as parameters, "|" as alternatives and ".*"
			rewrite: "/api/[1]/[2]", // rewrite url (optional, no rewriting if omitted)
				// using [1]..[N] array (optional parameter),
				// [1] will be replaced with parameter parsed from first url brackets "()"
			host: "example.com", // forward requests to specified host and port
			port: 80
		},
		all: {
			url:      ".*",
			host:     "example.com",
			port:     80
		}
	}

}
```