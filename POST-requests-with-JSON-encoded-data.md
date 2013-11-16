## Posting JSON encoded POST request body content.

The `format_query` method normally concatenates the request parameters into a `urlencode`d query string, we simply replace it with a method that returns JSON. This data will get passed directly to the `CURLOPT_POSTFIELDS` cURL option.

**Caveat:** This will `json_encode` GET request query data as well, so you'll need to manually append an appropriately formatted string to the first argument of any GET requests. 

```
<?php

class JSONClient extends RestClient {
    
    public function format_query($parameters){
        return json_encode($parameters);
    }
}

$client = new JSONClient(array(
    'base_url' => "http://example.com"
));

$result = $client->post('resource', array(
    'json_data_key' => "JSON Data Value"
));
```