Welcome to the Intruder-detection wiki!

**PLEASE NOTE:**
Project has been done in OpenCV version 3.3.1 and Python3. In order to be able to run the project you will need additional libraries like _argparse_, _imutils_ and _pygame_.

**HOW TO RUN:**
Run the script _intruder_detection.py_ with _--conf_ argument pointing to your _conf.json_ path.
At default, you should run the script like this: _"python intruder_detection.py --conf conf.json"_.

**CONFIGURATION:**
In order to have the best possible results you should play with some configuration arguments. Some values are good for certain cameras and video types, and some maybe don't work that well.

* "show_video" --> if set to true video output will be shown on your computer screen,
* "send_email" --> if set to true email will be sent in seperate thread after motion has been detected,
* "video_width" --> video width in pixels to resize to (you don't need very big resolution for motion detection, it will just negatively impact the performance),
* "min_upload_seconds" --> number of seconds between 2 consecutive uploads (if it's less than minimum number then the email won't be sent),
* "min_motion_frames" --> minimum number of frames to count as "motion",
* "camera_warmup_time" --> warmup time for your camera,
* "delta_thresh" --> can be set from 0 to 255, if it's too low then the smallest changes between frames will be detected,
* "min_area" --> minimum pixel area for motion detection (affects how big "area of motion" should be detected),
* "alarm_sound_path" --> path to alarm wav file (this alarm is played when the motion has been detected)
* "video" --> path to video file, should be null if you're using live feed from camera,
* "from_email" --> email address to send screenshots from (should be gmail account with enabled "using unsecure apps for sending email" option),
* "with_password" --> gmail account password,
* "to_email" --> email to send to screenshots of motion detection,
* "email_subject" --> subject of the email (with automatically added timestamp)