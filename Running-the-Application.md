# How To Run KU Polls
Author:  Teerapat Trepopsakulsin     
Revised: 14-9-2024

## Running the Application

1. Start the server in the virtualenv.
   - Activate virtualenv
        > Linux and MacOS:
        ```
        source env/bin/activate
        ```

        > MS Windows:
        ```
        env\Scripts\activate
        ```
   - run the django server
       ```
       python manage.py runserver
       ```

2. You should see this message printed in the terminal window:
   ```
   Starting development server at http://127.0.0.1:8000/
   Quit the server with CTRL-BREAK.
   ```
   If you get a message that the port is unavailable, then run the server on a different port (1024 thru 65535). 

   For example:
   ```
   python manage.py runserver 12345
   ```

3. In a web browser, navigate to <http://localhost:8000>. The KU Polls app should be displayed.

4. To stop the server, press CTRL-C in the terminal window. 
   Then exit the virtualenv by closing the window or typing:
   ```
   deactivate
   ```