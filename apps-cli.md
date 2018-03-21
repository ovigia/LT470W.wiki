# Apps e CLI


### Configurações

	- redshift
		
		~/.config/redshift.conf

		; Global settings for redshift
		[redshift]
		; Set the day and night screen temperatures
		temp-day=5700
		temp-night=3500

		; Set the location-provider: 'geoclue', 'geoclue2', 'manual'
		; type 'redshift -l list' to see possible values.
		; The location provider settings are in a different section.
		location-provider=manual

		; Configuration of the location-provider:
		; type 'redshift -l PROVIDER:help' to see the settings.
		; ex: 'redshift -l manual:help'
		; Keep in mind that longitudes west of Greenwich (e.g. the Americas)
		; are negative numbers.
		[manual]
		lat=38.7166700
		lon=-9.1333300

	- gnu screen
		
		~/.screenrc
		
			# cp paste do buffer ^[ -> cat|xsel ou xclip ^] ^d
			bindkey -m ' ' eval 'stuff \040' 'writebuf' 'exec sh -c "/usr/bin/xclip< /tmp/screen-exchange"'

			setenv BUFFERFILE "$HOME/.buffer" 
			bufferfile "$BUFFERFILE"

		For a raw and dirty implementation, install the package xsel, that allow command line interaction with then X clipboard, then put these lines in your ~/.screenrc

		bind > eval writebuf "exec sh -c 'xsel -nbi </tmp/screen-exchange'"
		bind y eval "exec sh -c 'xsel -bo >/tmp/screen-exchange'"

		then restart screen.

		Now, when you select something in screen copy/scrollback mode, and write paste buffer to a file with C-a >, you can move to the browser and paste the content of the clipboard as usual (for example with Ctrl-V).

		For the reverse, copy something in your browser with Ctrl-C, then go to screen and read the clipboard with the new command C-a y, then read the screen-exchange file into the paste buffer with C-a <, finally paste wherever you want with C-a ].

		For this to work the variable DISPLAY must be correctly set, and you must have access to the X server. This is not a problem when you are on a terminal running on the same X server, but if you run screen in a virtual terminal, e.g. tty1, then you may need to run xhost + on the X side, and export DISPLAY=:0 or similar on the terminal, before starting screen.


