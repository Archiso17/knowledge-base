# Nginx Mapdirectives, Config

user test -> run the worker process under the user test
worker_processes -> auto -> no of worker process to spawn  which do the most of the task 
worker_rlimit_nofile 32768 -> basically define the 1 worker process can spawn 32769 file descriptor to write /read 
error_log /to/path/error.log -> where should the error log resides
pid /run/nginx.pid -> where should the pid file resides

events {
	worker_connections 1024; -> each worker can listen for 1024 socket connection and handle it
	 multi_accept on; -> should multiples connection can be accept if  off -> 1 connection at a time
	 accept_mutex on; -> accpets new connections
	 
}
