These are the configuration variables set on the Heroku app:
* NODE_ENV: _production_ for P, _development_ otherwise
* DATABASE_URL: connection string for PG DB (_postgres://user:pass@host:port/dbname_)
* FACEBOOK_SECRET: secret for the Facebook social login
* GITHUB_TOKEN: secret for the connection to GitHub API, used by the feedback form
* RECAPTCHA_SECRET: secret for reCAPTCHA
* ERROR_PAGE_URL: _//rpt.altervista.org/progetti/l4w/l4w-error.html_
* MAINTENANCE_PAGE_URL: _//rpt.altervista.org/progetti/l4w/l4w-maintenance.html_
* SESSION_SECRET: random string, if this changes then existing sessions get invalidated
* TZ: _Europe/Rome_