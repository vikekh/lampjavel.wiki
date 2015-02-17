Welcome to the lampjavel-api wiki!

Routes
------

    POST   /channels                      (string name [, bool public])
    GET    /channels                      ([int limit, int offset, string sort])
    GET    /channels/<channelName>
    GET    /channels/<channelName>/images ([int limit, int offset, string sort])
    PUT    /channels/<channelName>        ([bool public])
    DELETE /channels/<channelName>
    
    POST   /images                        (string url)
    GET    /images                        ([int limit, int offset, string sort])
    GET    /images/<imageId>
    PUT    /images/<imageId>              (string url)
    DELETE /images/<imageId>