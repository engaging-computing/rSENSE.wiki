# Installing an rSENSE Server (Ubuntu)
1) Install Ruby.
```
sudo apt-get install ruby
```
2) Install RVM.<br>
Make sure that in your terminal Profile Preferences, under “Command”, you have “Run command as login shell” checked.
```
curl -sSL https://rvm.io/mpapis.asc | gpg2 --import -
curl -sSL https://get.rvm.io | bash -s stable
rvm install '2.3.0'
rvm use 2.3.0
```

3) Install qmake.
```
sudo apt-get install qt5-default libqt5webkit5-dev gstreamer1.0-plugins-base gstreamer1.0-tools gstreamer1.0-x 
```
4) Install LibreOffice.
```
sudo apt-get install libreoffice libreoffice-calc unoconv
```
5) Install Postgres.
```
sudo apt-get install postgresql
sudo apt-get install libpq-dev
```

6) Install Sqlite.
```
sudo apt-get install sqlite3 libsqlite3-dev
```

7) Install Rails.
```
sudo apt-get install rails
```

8) Install Git.
```
sudo apt install git
```

9) Fork the rSENSE repo. This creates your own copy of it owned by your GitHub profile.
Clone your repo.<br>
Make sure that you’re in the parent directory where you want to place the rSENSE folder.<br>
```
git clone https://github.com/[your-username]/rSENSE.git
cd rSENSE
git remote add upstream https://github.com/isenseDev/rSENSE.git
```

10) Reinstall Bundler so it uses the new Ruby version.
```
gem uninstall bundler
gem install bundler
bundle install
```

11)
```
rake db:migrate
rake db:migrate RAILS_ENV=test
```

12) Get your reCAPTCHA key (talk to someone in charge).<br>
Put the recaptcha key in your home directory in a file called “.recaptcha_key”.

13) Start the server!
You can access the page from `localhost:3000` by default.
```
rails server (shorthand: “rails s”)
```
14) ***Optionally*** (recommended for developers): copy the images and the database from the dev or production server for testing.  Images are found in ` rSENSE/public/media` and the database in `rSENSE/db/data.yml`.  Run a `rake db:load` to finish.

15) Visit your new development environment by opening a web browser and going to `localhost:3000`. Create a new user by following the directions on the screen. To complete your registration, return to the terminal window in which you started the server. Your verification email will have printed there. Use the link within that email to verify your account to allow access for more than 24 hours.

16) If image uploading is failing:
- First check the permissions of the media folder (/rSENSE/public/media/)
- If media upload is still failing, run: 
```
magick identify -version
```
- If this fails, follow [these](https://imagemagick.org/script/install-source.php) instructions to install ImageMagick (It comes on some versions of Linux by default)

17) Signing in to a local dev environment account
- First, use 'rails s' to start the your development server
- Navigate to 'Register' in the top right
- Fill out your account info
- Click the reCAPTCHA 
     - If you see a domain error, go [here](https://www.google.com/recaptcha/intro/index.html) as iSENSE --> Admin Console --> Settings --> Add your domain
     - If you need the reCAPTCHA key, contact a group member and add the contents of their file to: ~/.recaptcha_key
- Click 'Sign Up'
- In the console with the 'rails s' process running, you should see a large portion of markup/html that got printed
     - There should be a link with its href being your confirmation token. Follow this link to confirm your account
- This account will only exist locally for you. Not on dev/prod


# Deprecated Instructions:
Make sure your version of imagemagick is 6.7.7-10. Run “convert --version” to check.
If it isn’t you’ll have to [install it from the source](http://www.imagemagick.org/download/releases/ImageMagick-6.7.7-10.tar.xz).
```
sudo apt-get remove imagemagick
```
Export the Imagemagick folder and navigate there.
```
./configure
make 
sudo make install
sudo ldconfig /usr/local/lib
```