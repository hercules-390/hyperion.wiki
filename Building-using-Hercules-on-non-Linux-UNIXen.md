These notes were made from my experience with FreeBSD. 
# make
You need to install GNU `make`. 
On FreBSD it is in the ports collection and gets installed as gmake.
On others distributions you might need to compile it from the source.

If the system supplies its own `make` command, create an alias in the profile of the user that will be compiling Hercules:

<pre>
alias make='gmake'
</pre>