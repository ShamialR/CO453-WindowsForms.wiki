## Tasks 4.1 to 4.6 - Screenshots
### Tipster - OnLoad
![image](https://user-images.githubusercontent.com/58303547/80649777-9a699a80-8a6a-11ea-82dc-f8c313e0b200.png)
### Tipster - Calculate OnLoad
![image](https://user-images.githubusercontent.com/58303547/80650100-2da2d000-8a6b-11ea-89fd-326e281cddec.png)
### Tipster - Calculate No Tip - $100 Bill - 10 People - 0% Tip
![image](https://user-images.githubusercontent.com/58303547/80650273-99853880-8a6b-11ea-97d3-c78fcfa554c5.png)
### Tipster - Tip Normal - $100 Bill - 10 People - 10% Tip
![image](https://user-images.githubusercontent.com/58303547/80650234-85d9d200-8a6b-11ea-8da5-9a0ff3759d40.png)
### Tipster - Tip Generous - $100 Bill - 10 People - 15% Tip
![image](https://user-images.githubusercontent.com/58303547/80650363-c8031380-8a6b-11ea-8278-4c37ebdc45eb.png)
### Tipster - Tip Mad - $100 Bill - 10 People - 20% Tip
![image](https://user-images.githubusercontent.com/58303547/80650430-e701a580-8a6b-11ea-8d22-83622f073473.png)
### Tipster - Tip Mad - $5000 Bill - 5 People - 20% Tip
![image](https://user-images.githubusercontent.com/58303547/80650699-63948400-8a6c-11ea-9d56-52cb7cbda451.png)
### Tipster Test Table
| Test       | Values                          | Expected | Actual      |
|------------|---------------------------------|----------|-------------|
| No Tipping | £100 | 1 Person                 | £100     | £100        |
| No Tipping | £100 | 3 Person                 | £33.33   | £33.3333334 |
| No Tipping | £100 | 5 Person                 | £20      | £20         |
| No Tipping | £100 | 10 Person                | £10      | £10         |
| No Tipping | £777 | 6 Person                 | £129.5   | £129.5      |
| Tipping    | £100 | 10 Person | Normal Tip   | £11      | £11         |
| Tipping    | £100 | 10 Person | Generous Tip | £11.5    | £11.5       |
| Tipping    | £100 | 10 Person | Mad Tip      | £12      | £12         |
| Tipping    | £777 | 7 Person | Normal Tip    | £122.1   | £122.1      |
| Tipping    | £777 | 7 Person | Mad Tip       | £133.2   | £133.2      |