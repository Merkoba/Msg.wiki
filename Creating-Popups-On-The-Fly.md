    function pop(html)
    {
        var msg = Msg(
        {
            class: "green",
            enable_overlay: false,
            position: "bottomright",
            autoclose: true,
            autoclose_delay: 3000,
            enable_progressbar: true,
            persistent: false,
            lock: false
        });

        msg.show(html);
    }

    pop("Hello");