### Apache unexpected shutdown

I (Anubhav) was helped by this link as I was able to see the exact error (the error message shown by Apache is not very useful): https://stackoverflow.com/a/28784598
The reason of error for me was that I had moved the repo to a different directory with respect to its location when I had first set up the Apache server. So I just entered the correct directory address in two places in the 'httpd.conf' file.