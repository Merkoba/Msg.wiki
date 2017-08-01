If you want to have a more customized key detection system when Escape is pressed.

	var msg = Msg(
	{
		// Any other option you want
		close_on_escape: false
	});

	// Make a function to handle keyboard input

	document.addEventListener('keyup', function(e)
	{
		if(e.keyCode === 27)
		{
			// Do whatever you want
			// instance.is_open() or instance.is_highest() can be useful
		}
	});
