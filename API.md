***
### API
***
# Wie kann ich checken ob der Spieler in der Datenbank eingetragen ist?
Nutze dazu    

`if (HazeCoins.isRegistered(player)){`      
***
# Spieler Coins Hinzufügen entfernen oder setzen (Command)  
Geben
       
    if (args.length == 3){     
      String spieler = args[1];     
      int coins = Integer.valueOf(args[2]);     
      HazeCoins.addCoins(spieler, coins);    
    } 

Nehmen

    if (args.length == 3){     
      String spieler = args[1];     
      int coins = Integer.valueOf(args[2]);     
      HazeCoins.removeCoins(spieler, coins);    
    } 

Setzen

    if (args.length == 3){     
      String spieler = args[1];     
      int coins = Integer.valueOf(args[2]);     
      HazeCoins.setCoins(spieler, coins);    
    } 

***
# Vom Spieler die Coins erhalten
    if (args.length == 0) {
        int coins = HazeCoins.getCoins(player)
        p.sendMessage("Du hast" + coins + "Coins");
    } else if (args.length == 1){
        p.sendMessage("Der Spieler hat" + HazeCoins.getCoins(args[0]));
    }
    