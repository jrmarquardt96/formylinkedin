```python
from bs4 import BeautifulSoup as BS
import requests
import time

URL = "https://oldschool.runescape.wiki/w/Bestiary/Free-to-play"
Page = requests.get(URL)
Soup = BS(Page.content,"html.parser")

def extract_nums(inputstr, FLOAT = False):
    #teststr = "16 (Melee)10 (Magic) and -97.5%"
    nums = []
    fly = ''
    for c in inputstr:
        if (c.isdigit() or (FLOAT == True and c in ['-', '.'])):
            fly = fly + c
        elif fly !='':
            nums.append(fly)
            fly = ''
    if len(nums) == 0:
        return inputstr #"do nothing" case
    elif len(nums) ==1:
        return nums[0]
    else: 
        return nums

print(extract_nums("16 (Melee)10 (Magic) and -97.5%", True))
```

    ['16', '10', '-97.5']
    


```python
def HeaderPull(bs4obj):
    tableWithClassFIRST = bs4obj.find(
    'table', class_ = "wikitable sortable alternating-rows align-center-1 align-left-2 align-left-3 align-center-4 align-center-5 align-center-6 align-center-7 align-center-8 align-center-9")    
    tableheaders = tableWithClassFIRST.find_all('th') ##all the meat is wrapped in <th>...</th>
    #print('***COLUMNS***:\n\n')
    headers = []
    for t in tableheaders:
        targ = t.get_text().strip() ##https://www.crummy.com/software/BeautifulSoup/bs4/doc/#get-text
        headers.append(targ)
        #print(targ)
        spans = t.find_all('span') ##https://beautiful-soup-4.readthedocs.io/en/latest/#a-function
        for s in spans:
            if s.has_attr('title'):
                headers.append(s.get('title'))
                #print(targ)
    
    for h in headers:
        if h == '':
            headers.remove(h)
    headers.pop(1) #manual cleaning
    #print(headers, len(headers))
    return(headers)


#GOAL: take code from child data feed and make it in-line
def RowFeed(bs4obj):
    tableAsRows = []
    tablesWithClass = bs4obj.find_all(
    'table', class_ = "wikitable sortable alternating-rows align-center-1 align-left-2 align-left-3 align-center-4 align-center-5 align-center-6 align-center-7 align-center-8 align-center-9")

    childFields = ['Aggressive','XP bonus', 'Max hit']
    firstRow = HeaderPull(bs4obj) + childFields
    print(firstRow)
    tableAsRows.append(firstRow)
    for table in tablesWithClass: #this can be optimized perhaps; see note below
        rows = table.find_all('tr')
        for row in rows:
            cur = []       
            divs = row.find_all('td')
            for d in divs:
                targ = d.get_text().strip()
                if '%' in targ:
                    print('percent sign found in string', targ)
                    spans = d.find_all('span')
                    for s in spans:
                        if s.has_attr('title'):
                            targ += s.get('title')
                #print(targ)
                cur+=[targ]
            links = row.find_all("a")
            for l in links:
                if l.has_attr('href') and l['href'] !="/w/Free-to-play":
                    url = "https://oldschool.runescape.wiki"+l['href']
                    print(url) #delete when you feel better
                                        
                    requests.Session().close()
                    time.sleep(6) #this takes a long time; see note below
                    requests.Session()
                    newpage = requests.get(url)
                    newSoup = BS(newpage.content, "html.parser")
                    
                    childData = []                    
                    for t in childFields:
                        targetRow = newSoup.find(string = t)
                        
                        if targetRow is not None:
                            goodRow = targetRow.find_parent("tr")
                            targetContent = extract_nums(goodRow.find("td").get_text().strip(), True)
                        else:
                            targetContent = None
                            
                        childData.append(targetContent)
                    cur+=childData
                    
                    if len(cur)>0: 
                        cur.pop(0)
                        cur.pop(1) #manual cleaning
                        print("cur = ", cur)
                        tableAsRows.append(cur)
    return(tableAsRows)

with open('tableScrapeTEST08222026.txt','w') as file:
    data = RowFeed(Soup)
    for row in data:
        file.write(str(row)+'\n')
```

    ['Monster', 'Combat level', 'Hitpoints', 'Attack level', 'Defence level', 'Magic level', 'Ranged level', 'Stab defence', 'Slash defence', 'Crush defence', 'Magic defence', 'Light Ranged defence', 'Standard Ranged defence', 'Heavy Ranged defence', 'Flat armour', 'Elemental weakness', 'Aggressive', 'XP bonus', 'Max hit']
    https://oldschool.runescape.wiki/w/Duck
    cur =  ['DuckMale', '1', '3', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/Chicken
    cur =  ['ChickenFalador Farm', '1', '3', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '', 'No', None, '0']
    https://oldschool.runescape.wiki/w/Duck
    cur =  ['DuckFemale', '1', '3', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/Duckling
    cur =  ['Duckling', '1', '3', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/Chicken
    cur =  ['ChickenNormal', '1', '3', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '', 'No', None, '0']
    https://oldschool.runescape.wiki/w/Rat
    cur =  ['RatRegular', '1', '2', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/Rat
    cur =  ['RatStronghold of Security', '1', '2', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '', 'No', '0', '0']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Spider
    cur =  ['SpiderCommon', '1', '2', '1', '1', '1', '1', '-53', '-53', '-53', '-53', '-53', '-53', '-53', '0', '50%Fire elemental weakness', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/Narf
    cur =  ['Narf', '2', '7', '1', '1', '1', '1', '-5', '-5', '-5', '-5', '-5', '-5', '-5', '0', '', 'No', '0', '1']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Rabbit
    cur =  ['RabbitTirannwn', '2', '5', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '20%Fire elemental weakness', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man
    cur =  ['Man4', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Ram
    cur =  ['Ram2', '2', '8', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '20%Fire elemental weakness', 'No', '0', '1']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Ram
    cur =  ['Ram1', '2', '8', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '20%Fire elemental weakness', 'No', '0', '1']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Ram
    cur =  ['RamMonastery', '2', '8', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '20%Fire elemental weakness', 'No', '0', '1']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Ram
    cur =  ['RamSheared', '2', '8', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '20%Fire elemental weakness', 'No', '0', '1']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Giant_spider
    cur =  ['Giant spiderLevel 2', '2', '5', '1', '1', '1', '1', '-10', '-10', '-10', '-10', '-10', '-10', '-10', '0', '50%Fire elemental weakness', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Goblin
    cur =  ['GoblinLevel 2', '2', '5', '1', '1', '1', '1', '-15', '-15', '-15', '-15', '-15', '-15', '-15', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man
    cur =  ['ManVarrock', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man
    cur =  ['Man1', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Jonny_the_Beard
    cur =  ['Jonny the Beard', '2', '8', '1', '1', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man
    cur =  ['Man3', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man
    cur =  ['Man2', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man
    cur =  ['ManKaramja', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Jeff
    cur =  ['Jeff', '2', '7', '1', '1', '1', '1', '-10', '-10', '-10', '-10', '-10', '-10', '-10', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man
    cur =  ['ManFalador, 2', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man
    cur =  ['Man4, Musa Point', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    percent sign found in string 10%
    https://oldschool.runescape.wiki/w/Imp
    cur =  ['ImpNormal', '2', '8', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '10%Water elemental weakness', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/Hengel
    cur =  ['Hengel', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man
    cur =  ['ManFalador', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man
    cur =  ['ManAl Kharid', '2', '7', '1', '1', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Ram
    cur =  ['Ram3', '2', '8', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '20%Fire elemental weakness', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Wormbrain
    cur =  ['Wormbrain', '2', '5', '1', '1', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Rusty
    cur =  ['Rusty', '2', '7', '1', '1', '1', '1', '-15', '-15', '-15', '-15', '-15', '-15', '-15', '0', '', 'No', '0', '1']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Seagull
    cur =  ['SeagullLevel 2', '2', '6', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '20%Air elemental weakness', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/Woman
    cur =  ['Woman1', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Woman
    cur =  ['Woman2', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Woman
    cur =  ['WomanShayzien, 1', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Woman
    cur =  ['Woman3', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Anja
    cur =  ['Anja', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Cow
    cur =  ['Cow3', '2', '8', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Cow_calf
    cur =  ['Cow calf2', '2', '6', '1', '1', '1', '1', '-26', '-26', '-26', '-26', '-26', '-26', '-26', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Cow
    cur =  ['Cow1', '2', '8', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Cow_calf
    cur =  ['Cow calfFarmland', '2', '6', '1', '1', '1', '1', '-26', '-26', '-26', '-26', '-26', '-26', '-26', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Cow
    cur =  ['Cow2', '2', '8', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Cow_calf
    cur =  ['Cow calf1', '2', '6', '1', '1', '1', '1', '-26', '-26', '-26', '-26', '-26', '-26', '-26', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Woman
    cur =  ['WomanVarrock', '2', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Seagull
    cur =  ['SeagullLevel 3', '3', '10', '1', '1', '1', '1', '-42', '-42', '-42', '-42', '-42', '-42', '-42', '0', '20%Air elemental weakness', 'No', '0', '0']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_rat
    cur =  ['Zombie rat3', '3', '5', '2', '2', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Cuffs
    cur =  ['Cuffs', '3', '7', '1', '3', '1', '1', '5', '5', '5', '5', '5', '5', '5', '0', '', 'No', '0', '1']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_rat
    cur =  ['Zombie rat1', '3', '5', '2', '2', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Giant_rat_(Tutorial_Island)
    cur =  ['Giant rat (Tutorial Island)Unused, 2', '3', '3', '1', '1', '1', '1', '-100', '-100', '-100', '0', '-100', '-100', '-100', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Giant_rat_(Tutorial_Island)
    cur =  ['Giant rat (Tutorial Island)2020', '3', '3', '1', '1', '1', '1', '-100', '-100', '-100', '0', '-100', '-100', '-100', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Giant_rat_(Tutorial_Island)
    cur =  ['Giant rat (Tutorial Island)Unused, 1', '3', '3', '1', '1', '1', '1', '-100', '-100', '-100', '0', '-100', '-100', '-100', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Pheasant
    cur =  ['Pheasant4 tails', '3', '5', '3', '3', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-100', '1']
    https://oldschool.runescape.wiki/w/Chicken_(Tutorial_Island)
    cur =  ['Chicken (Tutorial Island)', '3', '3', '1', '1', '1', '1', '', '', '', '', '', '', '', '0', '', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/Monkey_(monster)
    cur =  ['Monkey (monster)Common', '3', '6', '2', '2', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Pheasant
    cur =  ['Pheasant1 tail', '3', '5', '3', '3', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-100', '1']
    https://oldschool.runescape.wiki/w/Pheasant
    cur =  ['Pheasant3 tails', '3', '5', '3', '3', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-100', '1']
    https://oldschool.runescape.wiki/w/Pheasant
    cur =  ['Pheasant2 tails', '3', '5', '3', '3', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-100', '1']
    https://oldschool.runescape.wiki/w/Drunken_man
    cur =  ['Drunken man', '3', '7', '1', '1', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Gardener
    cur =  ['GardenerLevel 3', '3', '7', '2', '5', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_rat
    cur =  ['Zombie rat2', '3', '5', '2', '2', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Giant_rat_(Tutorial_Island)
    cur =  ['Giant rat (Tutorial Island)Used', '3', '3', '1', '1', '1', '1', '-100', '-100', '-100', '0', '-100', '-100', '-100', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Giant_rat
    cur =  ['Giant ratLevel 3', '3', '5', '2', '2', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Man_(level_4)
    cur =  ['Man (level 4)Unused', '4', '13', '2', '1', '1', '1', '1', '1', '1', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Man_(level_4)
    cur =  ['Man (level 4)Normal', '4', '13', '2', '1', '1', '1', '1', '1', '1', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Gardener
    cur =  ['GardenerLevel 4', '4', '7', '1', '7', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Snake
    cur =  ['Snake2', '5', '6', '4', '3', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Monk
    cur =  ['MonkLevel 5', '5', '15', '2', '3', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Snake
    cur =  ['Snake1', '5', '6', '4', '3', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Snake
    cur =  ['Snake3', '5', '6', '4', '3', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Goblin_(Goblin_Village)
    cur =  ['Goblin (Goblin Village)Green', '5', '12', '3', '4', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Highwayman
    cur =  ['HighwaymanNo hood', '5', '13', '2', '2', '1', '1', '0', '3', '2', '0', '2', '2', '2', '0', '', 'Yes', '0', '1']
    percent sign found in string 40%
    https://oldschool.runescape.wiki/w/Frog
    cur =  ['Frog', '5', '8', '5', '3', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '40%Earth elemental weakness', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Goblin
    cur =  ['GoblinLevel 5', '5', '12', '3', '4', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Goblin_(Vault_of_War)
    cur =  ['Goblin (Vault of War)Level 5', '5', '5', '7', '4', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Goblin_(Goblin_Village)
    cur =  ['Goblin (Goblin Village)Red', '5', '12', '3', '4', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Boar
    cur =  ['BoarLevel 5', '5', '8', '5', '3', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '20%Fire elemental weakness', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Highwayman
    cur =  ['HighwaymanHood', '5', '13', '2', '4', '1', '1', '0', '3', '2', '0', '2', '2', '2', '0', '', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Mugger
    cur =  ['MuggerRegular', '6', '8', '5', '5', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Mugger
    cur =  ['MuggerVarlamore', '6', '8', '5', '5', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Giant_rat
    cur =  ['Giant ratLevel 6', '6', '10', '6', '2', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfWorker (8)', '7', '10', '6', '6', '1', '1', '0', '0', '0', '5', '10', '10', '10', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Farmer
    cur =  ['FarmerStraw hat, brown hair', '7', '12', '3', '8', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Farmer
    cur =  ['FarmerKhaki shirt, bracers', '7', '12', '3', '8', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Farmer
    cur =  ['FarmerStraw hat, black hair', '7', '12', '3', '8', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Farmer
    cur =  ['FarmerKhaki shirt, no bracers', '7', '12', '3', '8', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Farmer
    cur =  ['FarmerStraw hat, blonde hair', '7', '12', '3', '8', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Farmer
    cur =  ['FarmerGreen shirt, long sleeves', '7', '12', '3', '8', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Farmer
    cur =  ['FarmerGreen shirt, short sleeves', '7', '12', '3', '8', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Dark_wizard
    cur =  ['Dark wizardLevel 7', '7', '12', '5', '5', '6', '1', '0', '0', '0', '3', '0', '0', '0', '0', '', 'Yes', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 8 (Blue Moon Inn)', '8', '14', '6', '5', '1', '1', '1', '1', '0', '0', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dark_warrior
    cur =  ['Dark warriorLevel 8', '8', '17', '5', '5', '1', '1', '96', '79', '59', '0', '0', '0', '0', '0', '', 'Yes', '0.0', '2']
    https://oldschool.runescape.wiki/w/Wizard
    cur =  ['Wizard', '9', '14', '8', '5', '10', '1', '0', '0', '0', '3', '0', '0', '0', '0', '', 'No', '0', '4']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 9 (Sieglinde)', '9', '20', '6', '3', '1', '1', '9', '10', '10', '-3', '5', '5', '5', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Al_Kharid_warrior
    cur =  ['Al Kharid warrior', '9', '19', '7', '4', '1', '1', '12', '15', '10', '-1', '12', '12', '12', '0', '', 'No, unless one is attacked', '0', '2']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Big_frog
    cur =  ['Big frogLevel 10', '10', '18', '8', '4', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 10 (Adolpho)', '10', '18', '8', '3', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 10 (Gutrune)', '10', '18', '8', '3', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Guard_(dwarf)
    cur =  ['Guard (dwarf)2', '10', '16', '8', '9', '1', '1', '3', '4', '4', '2', '3', '3', '3', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 10 (Acelin)', '10', '18', '8', '3', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 10 (Wotan)', '10', '18', '8', '3', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 10 (Lydspor)', '10', '18', '8', '3', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfMining Guild (3)', '10', '12', '8', '10', '1', '1', '0', '0', '0', '5', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 10 (Siegfried)', '10', '18', '8', '3', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 10 (Adelino)', '10', '18', '8', '3', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 10 (Edelschwarz)', '10', '18', '8', '3', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Guard_(dwarf)
    cur =  ['Guard (dwarf)1', '10', '16', '8', '9', '1', '1', '3', '4', '4', '2', '3', '3', '3', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 10 (Fafner)', '10', '18', '8', '3', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 10 (Hagen)', '10', '18', '8', '3', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfWorker (5)', '10', '12', '8', '8', '1', '1', '0', '0', '0', '5', '10', '10', '10', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfStandard', '10', '16', '8', '6', '1', '1', '0', '0', '0', '5', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfMining Guild (2)', '11', '16', '8', '8', '1', '1', '0', '0', '0', '10', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfMining Guild (1)', '11', '16', '12', '8', '1', '1', '0', '0', '0', '5', '10', '10', '10', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfWorker (1)', '11', '16', '8', '8', '1', '1', '0', '0', '0', '5', '10', '10', '10', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Goblin_(Vault_of_War)
    cur =  ['Goblin (Vault of War)Level 11', '11', '7', '10', '7', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfWorker (2)', '11', '16', '8', '8', '1', '1', '0', '0', '0', '5', '10', '10', '10', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfWorker (3)', '11', '16', '8', '8', '1', '1', '0', '10', '10', '10', '20', '20', '20', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfWorker (7)', '11', '13', '10', '8', '1', '1', '0', '0', '0', '5', '10', '10', '10', '0', '', 'No', '0', '2']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Wolf
    cur =  ['WolfLevel 11', '11', '10', '10', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Fire elemental weakness', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfWorker (6)', '11', '18', '8', '10', '1', '1', '0', '0', '0', '5', '10', '10', '10', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Dwarf
    cur =  ['DwarfWorker (4)', '11', '16', '8', '8', '1', '1', '0', '0', '0', '5', '10', '10', '10', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Enraged_Boar
    cur =  ['Enraged Boar', '12', '25', '7', '5', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', None, '2']
    https://oldschool.runescape.wiki/w/Minotaur
    cur =  ['MinotaurLevel 12', '12', '10', '12', '10', '1', '1', '-21', '-21', '-21', '-21', '-21', '-21', '-21', '0', '', 'No', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 2', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Giant_frog
    cur =  ['Giant frogLevel 13', '13', '23', '10', '6', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'No', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 6', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 9', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 11', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    https://oldschool.runescape.wiki/w/Goblin_(Vault_of_War)
    cur =  ['Goblin (Vault of War)Level 13', '13', '16', '12', '7', '1', '1', '4', '6', '8', '4', '4', '4', '4', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Air_wizard
    cur =  ['Air wizard', '13', '25', '5', '10', '10', '0', '0', '0', '0', '15', '0', '0', '0', '0', '', 'No', '0', '1']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 10', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 5', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 8', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 4', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    https://oldschool.runescape.wiki/w/Water_wizard
    cur =  ['Water wizard', '13', '25', '5', '10', '10', '0', '0', '0', '0', '15', '0', '0', '0', '0', '', 'No', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 13', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(The_Restless_Ghost)
    cur =  ['Skeleton (The Restless Ghost)', '13', '18', '10', '7', '1', '1', '5', '5', '-5', '0', '5', '5', '5', '0', '35%Earth elemental weakness', 'Yes', '-97.5', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 12', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 3', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 1', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 13, 7', '13', '22', '8', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    https://oldschool.runescape.wiki/w/Fire_wizard
    cur =  ['Fire wizard', '13', '25', '5', '10', '10', '0', '0', '0', '0', '15', '0', '0', '0', '0', '', 'No', '0', '4']
    https://oldschool.runescape.wiki/w/Earth_wizard
    cur =  ['Earth wizard', '13', '25', '5', '10', '10', '0', '0', '0', '0', '15', '0', '0', '0', '0', '', 'No', '0', '6']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Flawed_Golem
    cur =  ['Flawed GolemGolem', '13', '25', '7', '6', '1', '1', '5', '5', '0', '2', '10', '10', '10', '1', '35%Earth elemental weakness', 'No', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Flawed_Golem
    cur =  ['Flawed GolemRubble', '13', '25', '7', '6', '1', '1', '5', '5', '0', '2', '10', '10', '10', '1', '35%Earth elemental weakness', 'No', '0', '3']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Wolf
    cur =  ['WolfLevel 14', '14', '15', '10', '10', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Fire elemental weakness', 'No', '0', '2']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Scorpion
    cur =  ['ScorpionLevel 14', '14', '17', '11', '11', '1', '1', '5', '15', '15', '0', '5', '5', '5', '0', '25%Fire elemental weakness', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/Unicorn
    cur =  ['Unicorn', '15', '19', '11', '13', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 15 (Aitan)', '15', '24', '15', '10', '1', '15', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Thief
    cur =  ['ThiefVarrock Gang, 4', '16', '17', '14', '12', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Thief
    cur =  ['ThiefPort Sarim', '16', '17', '14', '12', '0', '2', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Thief
    cur =  ['ThiefVarrock Gang, 1', '16', '17', '14', '12', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Thief
    cur =  ['ThiefStandard', '16', '17', '14', '12', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Thief
    cur =  ['ThiefVarrock Gang, 3', '16', '17', '14', '12', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Thief
    cur =  ['ThiefVarrock Gang, 2', '16', '17', '14', '12', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Goblin_(Vault_of_War)
    cur =  ['Goblin (Vault of War)Level 16', '16', '22', '13', '14', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Thief
    cur =  ['ThiefPort Sarim jail', '16', '17', '14', '12', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 17 (Alberich)', '17', '24', '15', '10', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 17 (Minarch)', '17', '24', '15', '10', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 17 (Siegmund)', '17', '24', '15', '10', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 17 (Fasolt)', '17', '24', '15', '10', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Barbarian
    cur =  ['BarbarianLevel 17 (Brunnhilde)', '17', '24', '15', '10', '1', '1', '0', '3', '2', '-3', '2', '2', '2', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Monk_of_Zamorak
    cur =  ['Monk of ZamorakLevel 17', '17', '10', '8', '12', '25', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '5']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 18, 4', '18', '24', '13', '18', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 18, 1', '18', '24', '13', '18', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 18, 3', '18', '24', '13', '18', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 18, 5', '18', '24', '13', '18', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 18, 1', '18', '24', '13', '18', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 18, 2', '18', '24', '13', '18', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 18, 6', '18', '24', '13', '18', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 18, 2', '18', '24', '13', '18', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 18, 3', '18', '24', '13', '18', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 18, 7', '18', '24', '13', '18', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Ghost_(Melzar%27s_Maze)
    cur =  ["Ghost (Melzar's Maze)1", '19', '25', '13', '18', '1', '1', '5', '5', '5', '-5', '5', '5', '5', '0', '50%Air elemental weakness', 'yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Ghost_(Melzar%27s_Maze)
    cur =  ["Ghost (Melzar's Maze)3", '19', '25', '13', '18', '1', '1', '5', '5', '5', '-5', '5', '5', '5', '0', '50%Air elemental weakness', 'yes', '0', '2']
    https://oldschool.runescape.wiki/w/Minotaur
    cur =  ['MinotaurUnused', '19', '13', '22', '15', '1', '1', '1', '1', '1', '1', '0', '0', '0', '0', '', 'No', '0', '2']
    percent sign found in string 30%
    https://oldschool.runescape.wiki/w/Black_bear
    cur =  ['Black bear', '19', '25', '15', '13', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '30%Fire elemental weakness', 'No', '0', '3']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Ghost_(Melzar%27s_Maze)
    cur =  ["Ghost (Melzar's Maze)2", '19', '25', '13', '18', '1', '1', '5', '5', '5', '-5', '5', '5', '5', '0', '50%Air elemental weakness', 'yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Ghost
    cur =  ['GhostLevel 19', '19', '25', '13', '18', '1', '1', '5', '5', '5', '-5', '5', '5', '5', '0', '50%Air elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Ghost_(Melzar%27s_Maze)
    cur =  ["Ghost (Melzar's Maze)4", '19', '25', '13', '18', '1', '1', '5', '5', '5', '-5', '5', '5', '5', '0', '50%Air elemental weakness', 'yes', '0', '2']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (battleaxe)', '19', '22', '15', '16', '1', '1', '5', '5', '5', '-4', '5', '5', '5', '0', '', 'No', '0', '3']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Ghost_(Melzar%27s_Maze)
    cur =  ["Ghost (Melzar's Maze)5", '19', '25', '13', '18', '1', '1', '5', '5', '5', '-5', '5', '5', '5', '0', '50%Air elemental weakness', 'yes', '0', '2']
    https://oldschool.runescape.wiki/w/Guard_(Doric%27s_hut)
    cur =  ["Guard (Doric's hut)", '19', '22', '15', '18', '1', '1', '5', '5', '5', '-4', '5', '5', '5', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (unarmed)', '19', '22', '15', '16', '1', '1', '5', '5', '5', '-4', '5', '5', '5', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Fortress_Guard
    cur =  ['Fortress Guard', '20', '22', '18', '15', '1', '1', '14', '18', '14', '-4', '15', '15', '15', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Fortress_Guard
    cur =  ['Fortress Guard', '20', '22', '18', '15', '1', '1', '14', '18', '14', '-4', '15', '15', '15', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Dark_wizard
    cur =  ['Dark wizardLevel 20', '20', '24', '17', '14', '22', '1', '0', '0', '0', '3', '0', '0', '0', '0', '', 'Yes', '0', '2']
    https://oldschool.runescape.wiki/w/Fortress_Guard
    cur =  ['Fortress Guard', '20', '22', '18', '15', '1', '1', '14', '18', '14', '-4', '15', '15', '15', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Fortress_Guard
    cur =  ['Fortress Guard', '20', '22', '18', '15', '1', '1', '14', '18', '14', '-4', '15', '15', '15', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Fortress_Guard
    cur =  ['Fortress Guard', '20', '22', '18', '15', '1', '1', '14', '18', '14', '-4', '15', '15', '15', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard_(Port_Sarim_jail)
    cur =  ['Guard (Port Sarim jail)1', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (sword, 2)', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard_(Port_Sarim_jail)
    cur =  ['Guard (Port Sarim jail)2', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (sword, 4)', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard_(Port_Sarim_jail)
    cur =  ['Guard (Port Sarim jail)5', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (sword, 1)', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard_(Port_Sarim_jail)
    cur =  ['Guard (Port Sarim jail)4', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardEdgeville 2', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard_(Port_Sarim_jail)
    cur =  ['Guard (Port Sarim jail)3', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (sword, 3)', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardVarrock 1', '21', '22', '19', '14', '1', '1', '24', '30', '25', '-9', '25', '25', '25', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardVarrock 7', '21', '22', '19', '14', '1', '1', '24', '30', '25', '-9', '25', '25', '25', '0', '', 'No', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 21, 1', '21', '24', '17', '17', '1', '1', '5', '5', '-5', '0', '5', '5', '5', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardVarrock 3', '21', '22', '19', '14', '1', '1', '24', '30', '25', '-9', '25', '25', '25', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardVarrock 6', '21', '22', '19', '14', '1', '1', '24', '30', '25', '-9', '25', '25', '25', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardVarrock 4', '21', '22', '19', '14', '1', '1', '24', '30', '25', '-9', '25', '25', '25', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardVarrock 5', '21', '22', '19', '14', '1', '1', '24', '30', '25', '-9', '25', '25', '25', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardEdgeville 3', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardEdgeville 4', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 21, 2', '21', '24', '17', '17', '1', '1', '5', '5', '-5', '0', '5', '5', '5', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 21, 3', '21', '24', '17', '17', '1', '1', '5', '5', '-5', '0', '5', '5', '5', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardEdgeville 1', '21', '22', '19', '14', '1', '1', '18', '25', '19', '-4', '20', '20', '20', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardVarrock 2', '21', '22', '19', '14', '1', '1', '24', '30', '25', '-9', '25', '25', '25', '0', '', 'No', '0', '3']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Grizzly_bear
    cur =  ['Grizzly bearLevel 21', '21', '27', '17', '15', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '20%Fire elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Melzar%27s_Maze)
    cur =  ["Skeleton (Melzar's Maze)1", '22', '29', '15', '17', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Shantay_Guard
    cur =  ['Shantay Guard', '22', '32', '17', '16', '0', '0', '12', '15', '18', '6', '15', '15', '15', '0', '', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Guard_Bandit
    cur =  ['Guard Bandit', '22', '27', '17', '17', '1', '1', '4', '8', '5', '1', '4', '4', '4', '0', '', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Melzar%27s_Maze)
    cur =  ["Skeleton (Melzar's Maze)3", '22', '29', '15', '17', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 22, 3', '22', '29', '15', '17', '1', '1', '5', '5', '-5', '0', '5', '5', '5', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 22, 4', '22', '29', '15', '17', '1', '1', '5', '5', '-5', '0', '5', '5', '5', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Monk_of_Zamorak
    cur =  ['Monk of ZamorakLevel 22', '22', '20', '18', '22', '25', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '0', '5']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Draynor_Manor)
    cur =  ['Skeleton (Draynor Manor)', '22', '29', '15', '17', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '-97.5', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Melzar%27s_Maze)
    cur =  ["Skeleton (Melzar's Maze)2", '22', '29', '15', '17', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 22, 1', '22', '29', '15', '17', '1', '1', '5', '5', '-5', '0', '5', '5', '5', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 22, 2', '22', '29', '15', '17', '1', '1', '5', '5', '-5', '0', '5', '5', '5', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (longbow, 2)', '22', '22', '15', '16', '1', '26', '5', '5', '5', '-4', '5', '5', '5', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (longbow, 3)', '22', '22', '15', '16', '1', '26', '5', '5', '5', '-4', '5', '5', '5', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Bandit
    cur =  ['BanditLevel 22', '22', '27', '17', '17', '1', '1', '0', '3', '2', '0', '0', '0', '0', '0', '', 'Yes', '0.0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (crossbow, 2)', '22', '22', '15', '16', '1', '26', '13', '17', '14', '-4', '15', '15', '15', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (longbow, 1)', '22', '22', '15', '16', '1', '26', '5', '5', '5', '-4', '5', '5', '5', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Guard
    cur =  ['GuardFalador (crossbow, 1)', '22', '22', '15', '16', '1', '26', '13', '17', '14', '-4', '15', '15', '15', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Weaponsmaster
    cur =  ['Weaponsmaster', '23', '20', '21', '21', '1', '1', '21', '23', '21', '-6', '20', '20', '20', '0', '', 'No (unless spoken to while being in the Black Arm Gang)', '0', '3']
    https://oldschool.runescape.wiki/w/Pirate
    cur =  ['PiratePort Sarim', '23', '20', '20', '20', '1', '1', '0', '1', '0', '0', '0', '0', '0', '0', '', 'No', '0', '3']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 24, 5', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 24, 2', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 24, 1', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 24, 3', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 24, 6', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Melzar%27s_Maze)
    cur =  ["Zombie (Melzar's Maze)", '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '3']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 24, 8', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 24, 2', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 24, 3', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 24, 9', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Spider
    cur =  ['SpiderStronghold of Security', '24', '22', '21', '21', '1', '1', '53', '53', '53', '53', '53', '53', '53', '0', '50%Fire elemental weakness', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/Warrior_(Thieving)
    cur =  ['Warrior (Thieving)Blonde', '24', '20', '22', '22', '1', '1', '40', '41', '37', '-10', '38', '38', '38', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Warrior_(Thieving)
    cur =  ['Warrior (Thieving)Goatee', '24', '20', '22', '22', '1', '1', '40', '41', '37', '-10', '38', '38', '38', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Warrior_(Thieving)
    cur =  ['Warrior (Thieving)Apricot', '24', '20', '22', '22', '1', '1', '40', '41', '37', '-10', '38', '38', '38', '0', '', 'No', '0', '3']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 24, 5', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 24, 4', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 24, 1', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie
    cur =  ['ZombieLevel 24, 7', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    https://oldschool.runescape.wiki/w/Warrior_(Thieving)
    cur =  ['Warrior (Thieving)Brown', '24', '20', '22', '22', '1', '1', '40', '41', '37', '-10', '38', '38', '38', '0', '', 'No', '0', '3']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Wilderness)
    cur =  ['Zombie (Wilderness)Level 24, 4', '24', '30', '19', '16', '1', '1', '9', '8', '12', '10', '11', '11', '11', '0', '50%Fire elemental weakness', 'Yes', '0', '2']
    https://oldschool.runescape.wiki/w/Warrior_(Thieving)
    cur =  ['Warrior (Thieving)Bald', '24', '20', '22', '22', '1', '1', '40', '41', '37', '-10', '38', '38', '38', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Warrior_(Thieving)
    cur =  ['Warrior (Thieving)Wind braids', '24', '20', '22', '22', '1', '1', '40', '41', '37', '-10', '38', '38', '38', '0', '', 'No', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 25, 2', '25', '17', '24', '24', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 25, 1', '25', '17', '24', '24', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 25, 5', '25', '17', '24', '24', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 25, 3', '25', '17', '24', '24', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 25, 4', '25', '17', '24', '24', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Ancient_Guardian
    cur =  ['Ancient GuardianGolem', '25', '40', '25', '25', '1', '1', '40', '40', '0', '5', '30', '30', '30', '0', '', 'Yes', '0', '7']
    https://oldschool.runescape.wiki/w/Black_Guard
    cur =  ['Black GuardLevel 25, 1', '25', '30', '20', '20', '1', '1', '3', '4', '4', '2', '3', '3', '3', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Black_Guard
    cur =  ['Black GuardLevel 25, 3', '25', '30', '20', '20', '1', '1', '3', '4', '4', '2', '3', '3', '3', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Black_Guard
    cur =  ['Black GuardLevel 25, 4', '25', '30', '20', '20', '1', '1', '3', '4', '4', '2', '3', '3', '3', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Goblin_(Vault_of_War)
    cur =  ['Goblin (Vault of War)Level 25', '25', '26', '22', '17', '1', '1', '14', '16', '18', '14', '14', '14', '14', '0', '', 'No', '0', '1']
    https://oldschool.runescape.wiki/w/Ancient_Guardian
    cur =  ['Ancient GuardianRubble', '25', '40', '25', '25', '1', '1', '40', '40', '0', '5', '30', '30', '30', '0', '', 'Yes', '0', '7']
    https://oldschool.runescape.wiki/w/Black_Guard
    cur =  ['Black GuardLevel 25, 2', '25', '30', '20', '20', '1', '1', '3', '4', '4', '2', '3', '3', '3', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Pirate
    cur =  ['PirateAsgarnian Ice Dungeon', '26', '23', '23', '23', '1', '1', '3', '2', '0', '0', '0', '0', '0', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Jail_guard
    cur =  ['Jail guard1', '26', '32', '19', '21', '1', '1', '8', '9', '10', '4', '9', '9', '9', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Jail_guard
    cur =  ['Jail guard4', '26', '32', '19', '21', '1', '1', '8', '9', '10', '4', '9', '9', '9', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Jail_guard
    cur =  ['Jail guard3', '26', '32', '19', '21', '1', '1', '8', '9', '10', '4', '9', '9', '9', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Jail_guard
    cur =  ['Jail guard2', '26', '32', '19', '21', '1', '1', '8', '9', '10', '4', '9', '9', '9', '0', '', 'No', '0', '3']
    https://oldschool.runescape.wiki/w/Giant_rat
    cur =  ['Giant ratLevel 26', '26', '25', '22', '22', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '1']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Giant_spider
    cur =  ['Giant spiderLevel 27', '27', '32', '20', '21', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Minotaur
    cur =  ['MinotaurLevel 27', '27', '22', '23', '25', '1', '1', '-10', '-10', '-10', '-21', '-10', '-10', '-10', '0', '', 'No', '0', '2']
    https://oldschool.runescape.wiki/w/Delrith
    cur =  ['Delrith', '27', '7', '32', '27', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', None, '3']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Flesh_Crawler
    cur =  ['Flesh CrawlerLevel 28', '28', '25', '60', '10', '1', '1', '15', '15', '15', '15', '15', '15', '15', '0', '20%Fire elemental weakness', 'Yes', '0', '1']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Hill_Giant
    cur =  ['Hill Giant1', '28', '35', '18', '26', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'Yes', '0', '4']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Hill_Giant
    cur =  ['Hill Giant2', '28', '35', '18', '26', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'Yes', '0', '4']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Hill_Giant
    cur =  ['Hill Giant3', '28', '35', '18', '26', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'Yes', '0', '4']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Hill_Giant
    cur =  ['Hill Giant4', '28', '35', '18', '26', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'Yes', '0', '4']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Hill_Giant
    cur =  ['Hill Giant5', '28', '35', '18', '26', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'Yes', '0', '4']
    https://oldschool.runescape.wiki/w/Hobgoblin
    cur =  ['HobgoblinHobgoblin (khaki)', '28', '29', '22', '24', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Hobgoblin
    cur =  ['HobgoblinHobgoblin (grey)', '28', '29', '22', '24', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Hobgoblin
    cur =  ['HobgoblinHobgoblin', '28', '29', '22', '24', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '3']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Hill_Giant
    cur =  ['Hill GiantScimitar and singlet', '28', '35', '18', '26', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'Yes', '0', '4']
    https://oldschool.runescape.wiki/w/Hobgoblin
    cur =  ['HobgoblinHobgoblin (brown)', '28', '29', '22', '24', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Hobgoblin
    cur =  ['HobgoblinHobgoblin (brown, armed)', '28', '29', '22', '24', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '3']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Hill_Giant
    cur =  ['Hill Giant6', '28', '35', '18', '26', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'Yes', '0', '4']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Hill_Giant
    cur =  ['Hill GiantHammer', '28', '35', '18', '26', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'Yes', '0', '4']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Hill_Giant
    cur =  ['Hill GiantBrassard', '28', '35', '18', '26', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '25%Earth elemental weakness', 'Yes', '0', '4']
    https://oldschool.runescape.wiki/w/Gunthor_the_brave
    cur =  ['Gunthor the brave', '29', '35', '22', '25', '1', '1', '12', '14', '10', '-1', '11', '11', '11', '0', '', 'Yes', '0', '4']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Mind_Golem
    cur =  ['Mind GolemGolem', '30', '40', '14', '25', '1', '1', '5', '5', '0', '2', '10', '10', '10', '1', '35%Earth elemental weakness', 'No', '0', '5']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Mind_Golem
    cur =  ['Mind GolemRubble', '30', '40', '14', '25', '1', '1', '5', '5', '0', '2', '10', '10', '10', '1', '35%Earth elemental weakness', 'No', '0', '5']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Stronghold_of_Security)
    cur =  ['Zombie (Stronghold of Security)Level 30, 2', '30', '30', '25', '20', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '4']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Stronghold_of_Security)
    cur =  ['Zombie (Stronghold of Security)Level 30, 1', '30', '30', '25', '20', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '4']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Stronghold_of_Security)
    cur =  ['Zombie (Stronghold of Security)Level 30, 3', '30', '30', '25', '20', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '4']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Brutus
    cur =  ['Brutus', '30', '58', '12', '10', '8', '1', '-7', '-7', '-7', '-3', '-7', '-7', '-7', '0', '25%Earth elemental weakness', 'Yes', '100.0', ['3', '19']]
    https://oldschool.runescape.wiki/w/Outlaw
    cur =  ['Outlaw2', '32', '20', '35', '25', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '3']
    https://oldschool.runescape.wiki/w/Outlaw
    cur =  ['Outlaw7', '32', '20', '35', '25', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '3']
    https://oldschool.runescape.wiki/w/Outlaw
    cur =  ['Outlaw6', '32', '20', '35', '25', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '3']
    https://oldschool.runescape.wiki/w/Outlaw
    cur =  ['Outlaw9', '32', '20', '35', '25', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '3']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/King_Scorpion
    cur =  ['King Scorpion', '32', '30', '30', '23', '1', '1', '5', '15', '15', '0', '5', '5', '5', '0', '20%Fire elemental weakness', 'Yes', '0', '4']
    https://oldschool.runescape.wiki/w/Outlaw
    cur =  ['Outlaw3', '32', '20', '35', '25', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '3']
    https://oldschool.runescape.wiki/w/Outlaw
    cur =  ['Outlaw1', '32', '20', '35', '25', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '3']
    https://oldschool.runescape.wiki/w/Outlaw
    cur =  ['Outlaw4', '32', '20', '35', '25', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '3']
    https://oldschool.runescape.wiki/w/Outlaw
    cur =  ['Outlaw8', '32', '20', '35', '25', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '3']
    https://oldschool.runescape.wiki/w/Outlaw
    cur =  ['Outlaw5', '32', '20', '35', '25', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '3']
    https://oldschool.runescape.wiki/w/Outlaw
    cur =  ['Outlaw10', '32', '20', '35', '25', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '3']
    https://oldschool.runescape.wiki/w/Black_Knight
    cur =  ['Black KnightHostile, male', '33', '42', '25', '25', '1', '1', '73', '76', '70', '-11', '72', '72', '72', '0', '', 'Yes', '0', '4']
    https://oldschool.runescape.wiki/w/Black_Knight
    cur =  ['Black KnightHostile, female', '33', '42', '25', '25', '1', '1', '73', '76', '70', '-11', '72', '72', '72', '0', '', 'Yes', '0', '4']
    https://oldschool.runescape.wiki/w/Black_Knight
    cur =  ['Black KnightPassive, female', '33', '42', '25', '25', '1', '1', '73', '76', '70', '-11', '72', '72', '72', '0', '', 'Yes', '0', '4']
    https://oldschool.runescape.wiki/w/Black_knight_(Port_Sarim_jail)
    cur =  ['Black knight (Port Sarim jail)', '33', '42', '25', '25', '1', '1', '73', '76', '70', '-11', '72', '72', '72', '0', '', 'Varies', '0', '4']
    https://oldschool.runescape.wiki/w/Black_Knight
    cur =  ['Black KnightPassive, male', '33', '42', '25', '25', '1', '1', '73', '76', '70', '-11', '72', '72', '72', '0', '', 'Yes', '0', '4']
    https://oldschool.runescape.wiki/w/Speedy_Keith
    cur =  ['Speedy Keith', '34', '37', '32', '27', '1', '1', '9', '8', '10', '0', '0', '0', '0', '0', '', 'No', '0', '4']
    https://oldschool.runescape.wiki/w/Black_Heather
    cur =  ['Black Heather', '34', '37', '32', '27', '1', '1', '9', '8', '10', '0', '0', '0', '0', '0', '', 'No', '0', '4']
    https://oldschool.runescape.wiki/w/Count_Draynor
    cur =  ['Count Draynor', '34', '35', '30', '30', '1', '1', '2', '1', '3', '0', '0', '0', '0', '0', '', 'Yes', '-97.5', '3']
    percent sign found in string 40%
    https://oldschool.runescape.wiki/w/Deadly_red_spider
    cur =  ['Deadly red spider', '34', '35', '30', '30', '1', '1', '15', '16', '7', '12', '16', '16', '16', '0', '40%Fire elemental weakness', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Donny_the_lad
    cur =  ['Donny the lad', '34', '37', '32', '27', '1', '1', '9', '8', '10', '0', '0', '0', '0', '0', '', 'No', '0', '4']
    https://oldschool.runescape.wiki/w/Ithoi_the_Navigator
    cur =  ['Ithoi the NavigatorAttackable', '35', '55', '1', '30', '30', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '-97.5', '6']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Flesh_Crawler
    cur =  ['Flesh CrawlerLevel 35', '35', '25', '80', '10', '1', '1', '15', '15', '15', '15', '15', '15', '15', '0', '20%Fire elemental weakness', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/White_Knight
    cur =  ['White KnightInitiate (m)', '36', '52', '27', '21', '1', '1', '83', '76', '70', '-11', '74', '74', '54', '0', '', 'No', '0', '6']
    https://oldschool.runescape.wiki/w/White_Knight
    cur =  ['White KnightInitiate (f)', '36', '52', '27', '21', '1', '1', '83', '76', '70', '-11', '74', '74', '54', '0', '', 'No', '0', '6']
    https://oldschool.runescape.wiki/w/Growthling
    cur =  ['Growthling', '37', '10', '40', '40', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '5']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Scorpion
    cur =  ['ScorpionLevel 37', '37', '37', '31', '31', '1', '1', '35', '15', '15', '30', '35', '35', '35', '0', '25%Fire elemental weakness', 'No', '0', '0']
    https://oldschool.runescape.wiki/w/White_Knight
    cur =  ['White KnightProselyte (m)', '38', '52', '30', '25', '1', '1', '83', '76', '70', '-11', '74', '74', '54', '0', '', 'No', '0', '6']
    https://oldschool.runescape.wiki/w/White_Knight
    cur =  ['White KnightProselyte (f)', '38', '52', '30', '25', '1', '1', '83', '76', '70', '-11', '74', '74', '54', '0', '', 'No', '0', '6']
    https://oldschool.runescape.wiki/w/White_Knight
    cur =  ['White KnightAcolyte (f)', '39', '52', '32', '27', '1', '1', '83', '76', '70', '-11', '74', '74', '54', '0', '', 'No', '0', '6']
    https://oldschool.runescape.wiki/w/White_Knight
    cur =  ['White KnightAcolyte (m)', '39', '52', '32', '27', '1', '1', '83', '76', '70', '-11', '74', '74', '54', '0', '', 'No', '0', '6']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Flesh_Crawler
    cur =  ['Flesh CrawlerLevel 41', '41', '25', '100', '10', '1', '1', '15', '15', '15', '15', '15', '15', '15', '0', '20%Fire elemental weakness', 'Yes', '0', '1']
    https://oldschool.runescape.wiki/w/Hobgoblin
    cur =  ['HobgoblinHobgoblin (armed)', '42', '49', '33', '36', '1', '1', '1', '1', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/White_Knight
    cur =  ['White KnightPartisan (f)', '42', '55', '32', '27', '1', '1', '83', '76', '70', '-11', '85', '85', '65', '0', '', 'No', '0', '6']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Moss_giant
    cur =  ['Moss giantLevel 42', '42', '60', '30', '30', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0.0', '6']
    https://oldschool.runescape.wiki/w/White_Knight
    cur =  ['White KnightPartisan (m)', '42', '55', '32', '27', '1', '1', '83', '76', '70', '-11', '85', '85', '65', '0', '', 'No', '0', '6']
    https://oldschool.runescape.wiki/w/Melzar_the_Mad
    cur =  ['Melzar the Mad', '43', '44', '37', '34', '40', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'Yes', '0', '5']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Stronghold_of_Security)
    cur =  ['Zombie (Stronghold of Security)Level 44, 3', '44', '40', '35', '40', '1', '1', '0', '0', '22', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '4']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Stronghold_of_Security)
    cur =  ['Zombie (Stronghold of Security)Level 44, 2', '44', '40', '35', '40', '1', '1', '0', '0', '22', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '4']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Stronghold_of_Security)
    cur =  ['Zombie (Stronghold of Security)Level 44, 1', '44', '40', '35', '40', '1', '1', '0', '0', '22', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '0', '4']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 45, 1', '45', '59', '32', '36', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton
    cur =  ['SkeletonLevel 45, 2', '45', '59', '32', '36', '1', '1', '9', '11', '-2', '1', '4', '4', '4', '0', '35%Earth elemental weakness', 'Yes', '0', '3']
    https://oldschool.runescape.wiki/w/Chaos_dwarf
    cur =  ['Chaos dwarf', '48', '61', '38', '28', '1', '1', '40', '34', '25', '10', '35', '35', '35', '0', '', 'Yes', '0', '6']
    https://oldschool.runescape.wiki/w/Catablepon
    cur =  ['CatableponLevel 49', '49', '40', '45', '40', '60', '1', '40', '30', '20', '20', '40', '40', '40', '0', '', 'Yes', '0', '6']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Body_Golem
    cur =  ['Body GolemRubble', '50', '60', '33', '45', '1', '1', '5', '5', '0', '2', '10', '10', '10', '2', '35%Earth elemental weakness', 'No', '0', '7']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Giant_spider
    cur =  ['Giant spiderLevel 50', '50', '50', '41', '31', '1', '1', '10', '10', '10', '10', '10', '10', '10', '0', '50%Fire elemental weakness', 'Yes', '0', '1']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Body_Golem
    cur =  ['Body GolemGolem', '50', '60', '33', '45', '1', '1', '5', '5', '0', '2', '10', '10', '10', '2', '35%Earth elemental weakness', 'No', '0', '7']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Stronghold_of_Security)
    cur =  ['Zombie (Stronghold of Security)Level 53, 3', '53', '50', '55', '48', '1', '1', '19', '18', '0', '20', '21', '21', '21', '0', '50%Fire elemental weakness', 'Yes', '0', '4']
    percent sign found in string 100%
    https://oldschool.runescape.wiki/w/Ice_giant
    cur =  ['Ice giantAsgarnia Ice Dungeon 2', '53', '70', '40', '40', '1', '1', '0', '3', '2', '0', '0', '0', '0', '0', '100%Fire elemental weakness', 'Yes', '0', '7']
    percent sign found in string 100%
    https://oldschool.runescape.wiki/w/Ice_giant
    cur =  ['Ice giant2', '53', '70', '40', '40', '1', '1', '0', '3', '2', '0', '0', '0', '0', '0', '100%Fire elemental weakness', 'Yes', '0', '7']
    percent sign found in string 100%
    https://oldschool.runescape.wiki/w/Ice_giant
    cur =  ['Ice giant3', '53', '70', '40', '40', '1', '1', '0', '3', '2', '0', '0', '0', '0', '0', '100%Fire elemental weakness', 'Yes', '0', '7']
    percent sign found in string 100%
    https://oldschool.runescape.wiki/w/Ice_giant
    cur =  ['Ice giantAsgarnia Ice Dungeon 1', '53', '70', '40', '40', '1', '1', '0', '3', '2', '0', '0', '0', '0', '0', '100%Fire elemental weakness', 'Yes', '0', '7']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Stronghold_of_Security)
    cur =  ['Zombie (Stronghold of Security)Level 53, 2', '53', '50', '55', '48', '1', '1', '19', '18', '0', '20', '21', '21', '21', '0', '50%Fire elemental weakness', 'Yes', '0', '4']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Zombie_(Stronghold_of_Security)
    cur =  ['Zombie (Stronghold of Security)Level 53, 1', '53', '50', '55', '48', '1', '1', '19', '18', '0', '20', '21', '21', '21', '0', '50%Fire elemental weakness', 'Yes', '0', '4']
    percent sign found in string 100%
    https://oldschool.runescape.wiki/w/Ice_giant
    cur =  ['Ice giant1', '53', '70', '40', '40', '1', '1', '0', '3', '2', '0', '0', '0', '0', '0', '100%Fire elemental weakness', 'Yes', '0', '7']
    percent sign found in string 100%
    https://oldschool.runescape.wiki/w/Ice_warrior
    cur =  ['Ice warriorNormal', '57', '59', '47', '47', '1', '1', '30', '40', '20', '10', '30', '30', '30', '0', '100%Fire elemental weakness', 'Yes', '0', '6']
    percent sign found in string 100%
    https://oldschool.runescape.wiki/w/Ice_warrior
    cur =  ['Ice warriorAsgarnia Ice Dungeon', '57', '59', '47', '47', '1', '1', '30', '40', '20', '10', '30', '30', '30', '0', '100%Fire elemental weakness', 'Yes', '0', '6']
    percent sign found in string 25%
    https://oldschool.runescape.wiki/w/Scorpion
    cur =  ['ScorpionLevel 59', '59', '55', '50', '50', '1', '1', '5', '15', '15', '0', '55', '55', '55', '0', '25%Fire elemental weakness', 'No', '0', '0']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Stronghold_of_Security)
    cur =  ['Skeleton (Stronghold of Security)1', '60', '70', '50', '40', '1', '1', '35', '35', '-5', '0', '35', '35', '35', '0', '35%Earth elemental weakness', 'Yes', None, '10']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Stronghold_of_Security)
    cur =  ['Skeleton (Stronghold of Security)2', '60', '70', '50', '40', '1', '1', '35', '35', '-5', '0', '35', '35', '35', '0', '35%Earth elemental weakness', 'Yes', None, '10']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Stronghold_of_Security)
    cur =  ['Skeleton (Stronghold of Security)3', '60', '70', '50', '40', '1', '1', '35', '35', '-5', '0', '35', '35', '35', '0', '35%Earth elemental weakness', 'Yes', None, '10']
    https://oldschool.runescape.wiki/w/Catablepon
    cur =  ['CatableponLevel 64', '64', '70', '55', '50', '45', '1', '50', '40', '30', '30', '50', '50', '50', '0', '', 'Yes', '0', '6']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Stronghold_of_Security)
    cur =  ['Skeleton (Stronghold of Security)4', '68', '70', '60', '60', '1', '1', '35', '35', '-5', '0', '35', '35', '35', '0', '35%Earth elemental weakness', 'Yes', None, '10']
    https://oldschool.runescape.wiki/w/Catablepon
    cur =  ['CatableponLevel 68', '68', '50', '65', '60', '60', '1', '50', '40', '30', '30', '50', '50', '50', '0', '', 'Yes', '0', '6']
    percent sign found in string 40%
    https://oldschool.runescape.wiki/w/Ankou
    cur =  ['AnkouLevel 75', '75', '60', '70', '60', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '40%Air elemental weakness', 'Yes', '0', '8']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Ghost
    cur =  ['GhostLevel 76', '76', '75', '63', '68', '1', '1', '45', '45', '5', '-5', '45', '45', '45', '0', '50%Air elemental weakness', 'Yes', '0', '2']
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Ghost
    cur =  ['GhostLevel 77', '77', '80', '63', '68', '1', '1', '55', '55', '5', '55', '55', '55', '55', '0', '50%Air elemental weakness', 'Yes', '0', '2']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Ogress_Warrior
    cur =  ['Ogress Warrior2', '82', '82', '68', '82', '60', '1', '10', '12', '12', '14', '16', '16', '16', '0', '20%Earth elemental weakness', 'Yes', '0', '8']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Ogress_Warrior
    cur =  ['Ogress Warrior1', '82', '82', '68', '82', '60', '1', '10', '12', '12', '14', '16', '16', '16', '0', '20%Earth elemental weakness', 'Yes', '0', '8']
    percent sign found in string 40%
    https://oldschool.runescape.wiki/w/Lesser_demon
    cur =  ['Lesser demonLevel 82', '82', '79', '68', '71', '1', '1', '0', '0', '0', '-10', '0', '0', '0', '0', '40%Water elemental weakness', 'Yes', '0', '8']
    percent sign found in string 40%
    https://oldschool.runescape.wiki/w/Lesser_demon_(Melzar%27s_Maze)
    cur =  ["Lesser demon (Melzar's Maze)", '82', '79', '68', '71', '1', '1', '0', '0', '0', '-10', '0', '0', '0', '0', '40%Water elemental weakness', 'Yes', '0', '8']
    percent sign found in string 40%
    https://oldschool.runescape.wiki/w/Ankou
    cur =  ['AnkouLevel 82', '82', '65', '80', '70', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '40%Air elemental weakness', 'Yes', '0', '8']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Ogress_Shaman
    cur =  ['Ogress Shaman', '82', '82', '68', '82', '68', '1', '12', '14', '14', '16', '8', '8', '8', '0', '20%Earth elemental weakness', 'Yes', '0', '8']
    percent sign found in string 30%
    https://oldschool.runescape.wiki/w/Elvarg
    cur =  ['Elvarg', '83', '80', '70', '70', '70', '1', '20', '40', '40', '30', '20', '20', '20', '0', '30%Water elemental weakness', 'Yes', '0', ['8', '70', '10', '-']]
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Stronghold_of_Security)
    cur =  ['Skeleton (Stronghold of Security)5', '85', '77', '74', '74', '1', '1', '79', '31', '20', '5', '70', '70', '70', '0', '35%Earth elemental weakness', 'Yes', None, '10']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Stronghold_of_Security)
    cur =  ['Skeleton (Stronghold of Security)6', '85', '77', '74', '74', '1', '1', '79', '31', '20', '5', '70', '70', '70', '0', '35%Earth elemental weakness', 'Yes', None, '10']
    percent sign found in string 35%
    https://oldschool.runescape.wiki/w/Skeleton_(Stronghold_of_Security)
    cur =  ['Skeleton (Stronghold of Security)7', '85', '77', '74', '74', '1', '1', '79', '31', '20', '5', '70', '70', '70', '0', '35%Earth elemental weakness', 'Yes', None, '10']
    percent sign found in string 40%
    https://oldschool.runescape.wiki/w/Ankou
    cur =  ['AnkouLevel 86', '86', '70', '75', '80', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '40%Air elemental weakness', 'Yes', '0', '8']
    percent sign found in string 40%
    https://oldschool.runescape.wiki/w/Greater_demon
    cur =  ['Greater demonLevel 92', '92', '87', '76', '81', '1', '1', '0', '0', '0', '-10', '0', '0', '0', '0', '40%Water elemental weakness', 'Yes', '0', '9']
    percent sign found in string 20%
    https://oldschool.runescape.wiki/w/Obor
    cur =  ['Obor', '106', '120', '90', '60', '1', '120', '35', '40', '45', '20', '20', '20', '20', '0', '20%Earth elemental weakness', 'Yes', '7.5', ['22', '26']]
    percent sign found in string 50%
    https://oldschool.runescape.wiki/w/Bryophyta
    cur =  ['Bryophyta', '128', '115', '130', '100', '90', '1', '0', '0', '0', '0', '0', '0', '0', '0', '50%Fire elemental weakness', 'Yes', '2.5', ['16', '10']]
    https://oldschool.runescape.wiki/w/Shade
    cur =  ['ShadeStronghold of Security', '159', '170', '130', '130', '1', '1', '0', '0', '0', '0', '0', '0', '0', '-3', '', 'No', '-97.5', '14']
    https://oldschool.runescape.wiki/w/Evil_Chicken
    cur =  ['Evil Chicken', '159', '120', '1', '126', '200', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '21']
    https://oldschool.runescape.wiki/w/Zombie_(Sepulchre_of_Death)
    cur =  ['Zombie (Sepulchre of Death)', '159', '170', '130', '130', '1', '1', '0', '0', '0', '0', '0', '0', '0', '0', '', 'No', '-97.5', '14']
    

May be worth investigating rotating proxies to reduce the need for sleeps, and threading to (slightly) enhance the speed of processing the 7 separate but similar tables.
