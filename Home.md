# Hospital Android App

## MQTT Protocol

### Login
1. Login in the app with `username`
2. Connect to MQTT; in the following `@username` stands for the user username.
3. Subscribe to `user/@username/hospitals` to retrieve the available hospitals as json. Expected format is
   ```
   [
      {
        "id":1,
        "name":"General"
      },
      {
        "id":2,
        "name":"Dasdasd"
      }
   ]
   ```

4. Publish selected `id` (integer) to `user/@username/hospital`.

5. Subscribe to selected hospital id config file at 'hospital/id/metadata'. Expected format is:

   ```
   {
	"equipment": [
            {
                "name": "X-Ray",
                "toggleable": true
            },
            {
                "name": "ER",
                "toggleable": false
            }
        ]
   }
   ```

## Update
1. Publish (integer) representing amount of equipment at 'hospital/id/equipment/name'

Where 'id' is the selected hospital id and 'name' is the equipment name (e.g. "ER")

## Logout
1. Publish `-1` (integer) to `user/@username/hospital`