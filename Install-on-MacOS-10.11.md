Proposed Checklist for Mac OS X 10.11 El Capitan  

- Install the Xcode command line utilities `xcode-select --install`
- Install Homebrew (instructions at http://brew.sh)
- Modify $PATH to use Homebrew `export PATH=/usr/local/bin:$PATH`
- Modify $PATH for GUI apps `launchctl setenv PATH "/usr/local/bin:$PATH"`
- Install the latest Ruby `brew install ruby`
- Install the latest Jekyll `gem install jekyll`

Note: Homebrew is designed to work without using sudo.