* Robots attempt to join the same network.
* They try to access the IP related to their robot type. That way, robots of different types can access separate web pages with the relevant UI and code for their application.
  * as an example, a Demobot Dancebot and Mothership will attempt to access 192.168.1.1, where Demobot Polargraph will attempt to access 192.168.1.2.
* If the IP they attempt to access does not exist yet, the robots will attempt to setup their own server endpoint at their assigned IP.
  * Robots running on **ESP32s** will spin up their server on the esp32, and manage a shared data structure on the robot.
  * Robots running on **RPIs** will spin up their server on the RPI, and utilize either couchdb or a local text file to manage robots.
  * These data/file structures are ROBOT TYPE specific. That is, the Polargraph on its ESP32 will spin up its own server and the Dancebot will spin up its own server with separate data structures. Likewise, status.json files on the RPI robots will only include data for the robot type it represents.
     * We can assume that since a ROBOT TYPE joins only a specific IP, we will not have collisions.