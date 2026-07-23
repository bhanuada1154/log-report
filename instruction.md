There is an Apache-style access log at /app/access.log. Parse it and write a JSON
summary to /app/report.json (a single JSON object, UTF-8).

The report must contain exactly these three keys:

1. total_requests — integer; the number of non-empty log lines.
2. unique_ips — integer; the count of distinct client IP addresses (the first
   whitespace-separated field on each line).
3. top_path — string; the request path (the target of the HTTP request line) that
   appears most often across all requests.

Success criteria:
1. /app/report.json exists and is a valid JSON object.
2. report["total_requests"] equals the number of non-empty lines in the log.
3. report["unique_ips"] equals the number of distinct client IPs.
4. report["top_path"] equals the most frequently requested path.
