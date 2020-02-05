# Integrations 

## Polybar https://github.com/polybar/polybar

__Add following lines to your Polybar configfile:__

   [module/labstatus]
   type = custom/script
   exec = ~/bin/SpaceApiCli.py 
   interval = 300
   click-middle = ~/bin/SpaceApiCli.py 
   click-right = ~/bin/SpaceApiCli.py -w