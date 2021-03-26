You'd think so, right?

    %dw 2.0
    output application/java
    ---
    {a:1}++{a:2}

Output

    {a:2}

But

    %dw 2.0
    output application/json
    ---
    {a:1}++{a:2}

Output

    {"a":1,"a":2}

