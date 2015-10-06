# HowTo

    use any http client to send json encoded params to server and wait for response.

Examples: 

Python version:

    import requests
    
    resp = requests.post("service_host", json={"method": "Login", "params": ["test", "123"], "id": 1})
    res = resp.json()
    print res['result'], res['error']

JQuery version:
    
    $.ajax({
            type: "POST",
            url: "service_host",
            data: JSON.stringify({"method": "Login", "params": ["test", "123"], "id": 1}),
            success: function(resp) {
                        console.log(resp['result']);
                     },
            dataType: "json"
           });

client ought to check result['error']. If nothing happens, result['error'] will always be null otherwise 

there will be a json object which indicates what happened.



