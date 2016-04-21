## QA Automation Testing Script Tutorial

### Install to computer in order to run the test script 
- Install Xcode - Command Line Tools for Mac if not already installed   
To install Xcode, visit: https://developer.apple.com/xcode/

OR 
- Install Sublime text - Text editor for code   
To install Sublime text, visit: https://www.sublimetext.com/

- Install Command Line Tools  
To install command Line Tools, visit: https://developer.apple.com/downloads/index.action?name=for%20Xcode%20

- Install Ruby Version Manager(https://rvm.io/)and Ruby 1.9.3 or greater:  
1. Install ‘\curl -L https://get.rvm.io | bash’
2. Verify installation: ‘rvm list’
3. If there’s an error, switch your shell to bash: ‘/bin/bash -- login’ then try again
- Install Ruby 2.0.0: ‘rvm install 2.0.0’ 
http://rubyinstaller.org/downloads/archives
- Install Capybara and its dependencies: ‘gem install capybara’
- Install RSpec and its dependencies: ‘gem install rspec’
- Install Selenium-Webdriver: ‘gem install selenium-webdriver’
- Download Chromedriver from http://chromedriver.storage.googleapis.com/index.html?path=2.6/  
Choose chromedriver_mac32.zip  
Download, Extract, then move it to /usr/local/bin

### Clone the Selenium project to Desktop 
“cd ~/Deskop”  
“git clone https://github.com/rgenerator/.git”

### To Execute the Script 
1. Open up the Terminal  
2. “cd ~/Desktop/selenium/capybara_poc”    
3. "rspec spec/clerk/filename.rb 

### To Execute PlayStation Script 
1. Open up the Terminal 
2. “cd ~/Desktop/selenium/capybara_poc/playstation” 
3. "ruby filename.rb"
