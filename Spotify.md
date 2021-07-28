### OAuth Token

Easiest way to get a Spotify token is through the developer console.

1. Visit [this](https://developer.spotify.com/console/get-users-profile/?user_id=hpox7s5zt397lu11zh3uk5dbv) page.  
2. Click "Get Token"  
3. Click "Request Token"  
4. Copy token from input box

### Example  
   
```ts
import { avatar, config } from 'fetch-avatar';

config.set('spotify', 'spotify token here');
avatar.spotify('hpox7s5zt397lu11zh3uk5dbv').then(console.log);
```
  

### User ID

Your User ID can be found when you open your Spotify profile, the URL will be something like:  

```
https://open.spotify.com/user/hpox7s5zt397lu11zh3uk5dbv
```

The last part `hpox7s5zt397lu11zh3uk5dbv` is the User ID. Not all IDs are as ugly as mine, older accounts or special users have IDs that are words or numbers.   
EG: `wizzy` and `124859559`
  
