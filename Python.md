
## On Being Pythonic

My code style is atrocious (from working in mainly Java/C++), so I'm currently using autopep8 religiously. Pylint is very handy, but can be very annoying at times. 

Resources: 
 - https://google.github.io/styleguide/pyguide.html
 - https://www.pylint.org/
 - https://pypi.python.org/pypi/autopep8/
 - http://python-guide-pt-br.readthedocs.io/en/latest/writing/structure/

```bash
 pip install pylint
 pip install --upgrade autopep8
```

## Things Learned

- default parameters are not only handy for functions, but for overloaded constructor use
- argparse is super useful for those handy command line options
- urllib2 is not as nice as urllib, e.g., one can't examine html if a bad response code (e.g. 404) is received
- pickling data is handy for storage and queues