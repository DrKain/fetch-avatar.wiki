### Bot Token  

Obtaining a token to use in this app is very simple and can be used across multiple apps. If you already have a bot feel free to use your existing token, otherwise follow this guide to create a new one:  
  
1. Visit [this](https://discord.com/developers/applications) page  
2. Click "New Application"  
3. Give it a name and continue  
4. On the sidebar to the left, click the "Bot" tab  
5. Click "Add a bot"  
6. Copy the token 

### Example  
   
```ts
import { avatar, config } from 'fetch-avatar';

config.set('discord', 'bot token here');
avatar.discord('306861289609887755').then(console.log);
```
  
### Avatar Sizes  
  
Discord allows 9 different avatar sizes: 16, 32, 64, 128, 256, 1024, 2048 and 4096  
Passing any other value will probably throw an error in the code, and even if it doesn't the image returned will be invalid.  
  
