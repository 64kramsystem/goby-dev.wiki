Automatic tab handling, at git level:

    git config filter.tabify.clean "unexpand --tabs=2 --first-only"
    echo "*.go filter=tabify" >> .git/info/attributes