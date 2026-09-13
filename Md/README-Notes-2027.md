## Delete Permenetly, without moving to Trash
- To delete a file permanently without moving it to the Trash, you can use the following key strokes:
    - select the file or folder you want to delete on file-explorer
    - press `Cntrl + Shift + Delete` on your keyboard
## Xampp MySQL shutdown unexpectedly
### Recover process
- Stop XAMPP and close the Control Panel completely. Ensure no mysqld.exe processes are running in Task Manager.
ctrl+Alt+Del /Task Manager 
- Navigate to your XAMPP installation folder (e.g., C:\xampp\mysql\).
- Rename the data folder to data_old. This is your backup in case something goes wrong.
- Copy the backup folder and paste it in the same directory, renaming the copy to data. XAMPP includes a clean, default data folder here.
- Restore your databases from the old folder:
    - Open the data_old folder.
    - Copy all folders except 
        - mysql
        - performance_schema
        - phpmyadmin 
        - and paste them into the new data folder.
    - Copy the ibdata1 file from data_old and paste it into the new data folder, overwriting the existing one if asked.
- Restart the machine 
- Start XAMPP as Administrator (right-click the icon and select "Run as administrator") and start
