# -*- coding: utf-8 -*-
"""
Created on Thu Nov  2 11:10:19 2017

@author: Danial
"""
from urllib.request import urlopen 
from bs4 import BeautifulSoup 
import pandas as pd


prop_name=[]
location=[]
prop_type=[]
title_type=[]
bedroom_no=[]
bathroom_no=[]
prop_size=[]
other_info=[]
prop_price=[]

#To extract information of property from property page
def propertyfact(soup):
    prop_name.append(soup.find('h2',{"class":"roboto"}).text)
    print(prop_name)
    location.append(soup.find('dd',{'class':'loc_dd'}).text)
    fact=soup.find('dl',{'class':'params_dl'})
    try:
        prop_type.append(fact.find_all('dt')[0].text+" "+fact.find_all('dd')[0].text)
    except:
        prop_type.append("NA")
    try:
        title_type.append(fact.find_all('dt')[1].text+" "+fact.find_all('dd')[1].text)
    except:
        title_type.append("NA")
    try:
        bedroom_no.append(fact.find_all('dt')[2].text+" "+fact.find_all('dd')[2].text)
    except:
        bedroom_no.append("NA")
    try:
        bathroom_no.append(fact.find_all('dt')[3].text+" "+fact.find_all('dd')[3].text)
    except:
        bathroom_no.append("NA")
    try:
        prop_size.append(fact.find_all('dt')[4].text+" "+fact.find_all('dd')[4].text)
    except:
        prop_size.append("NA")
    try:
        other_info.append(fact.find_all('dt')[5].text+" "+fact.find_all('dd')[5].text)
    except:
        other_info.append("NA")
    try:
        prop_price.append(soup.find('dd',{'class':'dd-price'}).text)
    except:
        prop_price.append("NA")

#To get all link of property in one website page    
def propertyurl(soup):
    itemlist=soup.find('div',{'id':'list-view-ads','class':'list_view_ads'})
    propurl=[]
    for link in itemlist.find_all('h2',{'class':'list_title'}):
        for link2 in link('a'):
            propurl.append(link2.get('href',None))
    propurl.remove('https://www.mudah.my/honeypot.html')
    return propurl

#To get soup file
def urlreader(url):
    while True:
        try:
            print("success")
            html = urlopen(url).read()
        except:
            print("fail")
            continue
        else:
            soup = BeautifulSoup(html, "html.parser")
            break
    return soup

# To get url for next page until end page
def allpage(soup):
    test=soup.find_all('span',{'class':'non-active nohistory'})
    proppage=[]
    #print(test)
    for link in test:
        proppage.append(link.a.get('href'))
        #print(proppage)
    return proppage
#This part not finish yet, Very scare if error, please try on jupyter first
def mudahscrapper(url="",propertyarea="KL"):
    url=url
    mainsoap=urlreader(url)
    
    #Get url
    firstpage=propertyurl(mainsoap)
    #Get fact
    for house in firstpage:
        factsoap=urlreader(house)
        propertyfact(factsoap)
    
    #URl for all page  
    pagesoap=allpage(mainsoap)
    #url for property in certain page
    if len(pagesoap)!=0:
        for page in pagesoap:
            factsoap=urlreader(page)
            housesurl=propertyurl(factsoap)
            for house in housesurl:
                housesoap=urlreader(house)
                propertyfact(housesoap)
        
        
    mudahdata=pd.DataFrame({'Property Name':prop_name,'Property Location':location,
                   'Property Type':prop_type,'Title type':title_type,
                   'No of Bedroom':bedroom_no,'No of Bathroom':bathroom_no,
                   'Property Size':prop_size,'Bumi info':other_info,
                   'Property Price':prop_price})

    filename=propertyarea
    mudahdata.to_csv('mudahproperty'+filename+'.csv', index=False)  
    
mudahscrapper()    