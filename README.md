# Strapi plugin ActivityLog

This is a legacy Strapi plugin using the `strapi.config.middleware` API and configuration layout. Check compatibility with your installed Strapi version before installing it; this README does not establish support for newer Strapi versions. Run the following in an existing compatible Strapi application.

```
yarn add strapi-plugin-activitylog
yarn build
yarn develop
```

**Settings**
- ./config/middleware.js
```
settings: {
	activitylog: {
		enabled: true,
		adminlogdb: ["DELETE"], // Choose only the necessary methods for admin activity
		adminlogconsole: null, // Array of methods to log to console for admin panel activity
		apilogdb: ["DELETE"], // Choose only the necessary methods for API activity
		apilogconsole: null // Array of methods to log to console for api activity
	}
}
```

To include updates or creates, add `"PUT"` or `"POST"` only where your audit requirements justify logging them. The example is opt-in configuration; it does not change plugin defaults.

**Privacy and retention:** The middleware records request metadata such as account email/ID, IP address, route, parameters, and query values. It currently excludes the request body and filters keys named exactly `password` and `token`, but that is not comprehensive redaction. Do not put credentials, API keys, tokens, or other secrets in URLs, parameters, or query strings. Treat logs as potentially containing personal data; limit access, record only the operations needed for your audit, and define retention/deletion and redaction policies appropriate to your application before enabling logging.
