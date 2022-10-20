RPC stands for remote procedure call, simply put, allowing your server to execute code on client's side.

In this document, you will learn how to invoke RPC and how to get response back.

# Invoking RPC
In order to invoke RPC, your server must first construct message body.

Message body is JSON encoded string, that contains information about what method to call, with what parameters and what is the request ID (optional).

Message body looks as follows:
```lua
{
  id = 123,
  method = "MethodName",
  params = {
    param1 = "Hello",
    param2 = "world"
  }
}
```
and when encoded using JSON:
```json
{
  "id" : 123,
  "method" : "MethodName",
  "params" : {
     "param1" : "Hello",
     "param2" : "World"
  }
}
```

So we have message body constructed now and even encoded, it's time to invoke call on client's side. To do that, you can choose from invoking for all clients, invoking for one client and invoking for all except one.
To invoke for one player, simply call:
```lua
g_gameRules.onClient:ClStartWorking(player.actor:GetChannelId(), <<some random entity id, i.e. chat entity>>, "@" .. encodedMessage)
```
To invoke for all except one:
```lua
g_gameRules.otherClients:ClStartWorking(player.actor:GetChannelId(), <<some random entity id, i.e. chat entity>>, "@" .. encodedMessage)
```
and to call for all clients:
```lua
g_gameRules.allClients:ClStartWorking(<<some random entity id, i.e. chat entity>>, "@" .. encodedMessage)
```

# Getting response from RPC
Some RPC calls might return some value, for example UUID call can give you back hashed hardware ID, static profile ID about player.

Remember the `id` passed in previous section as part of message body? So now that `id` comes to use, because it allows you to assign response to your request.
Client sends you response in form of chat command `!rpc` with JSON encoded message similar to request structure.

Response structure looks as follows:
```json
{
  "id" : <<id from request>>,
  "method" : <<method from request>>,
  "params" : <<response body>>
}
```

## Example
In this example, we will attempt to receive hashed harware ID of player, first of all, to ease things for us, let's use some JSON library for Lua, you can find any that suits your needs, in this example, it's gonna simply be `json.encode` to encode and `json.decode` to decode.

```lua
function RPCToPlayer(player, method, params, callback)
  RPC_CALLBACKS = RPC_CALLBACKS or {} -- container for RPC callbacks
  RPC_COUNTER = (RPC_COUNTER or 0) + 1 -- create ID counter
  local body = json.encode({ id = RPC_COUNTER, method = method, params = params })
  if callback then -- if callback is provided, remember it
    RPC_CALLBACKS[RPC_COUNTER] = callback
  end
  -- send request to client
  g_gameRules.onClient:ClStartWorking(player.actor:GetChannelId(), player.id, "@" .. body)
end

-- it might vary for your SSM, but imagine that text is that stuff behind !rpc in chat message, i.e. !rpc hello world -> text = "hello world"
AddChatCommand("rpc", function(self, player, msg, text)
  RPC_CALLBACKS = RPC_CALLBACKS or {} -- safety check in case this container doesn't exist
  local body = json.decode(text) -- because text is string, we need to decode it into Lua object
  -- if decoding was successful and response contains ID and we have callback for that ID, call back our callback :D
  if body ~= nil and body.id and type(RPC_CALLBACKS[body.id]) == "function"  then 
    pcall(RPC_CALLBACKS[body.id], body.params) -- safely call callback in case it causes error, it doesn't crash our code here
    RPC_CALLBACKS[body.id] = nil -- clean up
  end
end, { TEXT });
```

Now when all of this is ready, it's time to get info!
```lua
RPCToPlayer(player, "UUID", { salt = "ABCDEFGH" }, function(response)
  if response.uuid then
    player.hwid = response.uuid
    player.static_id = resonse.id
    player.language = response.locale
  end
end)
```

# How is this secure if at all?
Well, you might ask, how is this secure that server can call code here and there and might even do suspicious things.

Answer is simple, since RPC is only for Lua, sfwcl during it's launch removes all dangerous functions from Lua. Those are:
 - everything related to `os` library is removed
 - everything related to `io` library is removed
 - making it impossible to retrieve private information about users such as passwords or login e-mail
 - making it impossible to intercept communication between client and CryMP server, not even hooking `CPPAPI.AsyncConnectWebsite` helps here
