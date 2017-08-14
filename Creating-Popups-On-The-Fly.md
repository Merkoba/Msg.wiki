    function pop(html)
    {
        var msg = Msg(
        {
            preset: "popup" // or "popup_autoclose"
            // Other options
        });

        msg.show(html);
    }

    pop("Hello");