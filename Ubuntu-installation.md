Install from source (in `/usr/local`):

    wget https://storage.googleapis.com/golang/go1.9.linux-amd64.tar.gz -O /tmp/golang-1.9.tar.gz
    tar xv -C /usr/local -f /tmp/golang-1.9.tar.gz
    mv /usr/local/go /usr/local/go-1.9

`$GOBY_ROOT` needs to be set in order to work with Goby. One place where it can be set is `~/.bash_profile`:

    # Execute this if GOPATH is not set already in the file. Setting it to $HOME is a common setup,
    # and will result in the go workspace being created in `$HOME/go`.
    echo "export GOPATH=$HOME" >> $HOME/.bashrc

    echo "export GOBY_ROOT=$GOPATH/src/github.com/goby-lang/goby" >> $HOME/.bashrc

    # Add the go workspace binaries to the path
    echo "export PATH=$PATH:$GOPATH/bin" >> $HOME/.bashrc

Handy shell function for go version switching:

    # Switch ruby; assumes go versions to be installed as `/usr/lib/go-1.X`, and requires Ruby.
    function goswitch {
      if [[ "$#" != 1 ]] || [ "$1" = "-h" ] || [ "$1" = "--help" ]; then
        echo 'Usage: goswitch <version>'
      else
        export PATH=$(ruby -pe 'sub %r[/usr/lib/go-\d\.\d+/bin], ""' <<< $PATH)
        export PATH="$PATH":/usr/lib/go-$1/bin
      fi
    }

    # Sample execution.
    goswitch 1.9
