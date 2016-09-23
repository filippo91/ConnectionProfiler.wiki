We choose a noSQL solution to store the application Data.

Data are related to downloads metrics gathered by a proxy component that users have to install on their devices in order to trace their activity on the Internet.

We have just one MongoDB collection where documents are structured as follows:
- id;	
- uuid;
- client_address;
- asnum;
- asname;
- server_address;
- server_domain;
- url;
- size;
- duration;
- download_speed;
- connect_time;
- resource_type;
- timestamp;
