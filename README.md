# DBMS Assignment 1: CampusBites ERD

**Name:** Shakeerunnisa Shaik 
**Course:** DBMS 

## About
An ER diagram for CampusBites, a campus food delivery app, drawn in draw.io from 15 written business rules.

## Files
- `Shakeerunnisa_Shaik_ERD_CampusBites_Assignment.pdf`: rule table, ER diagram, validation table, questions and reflection
- `campusbites.drawio`: editable diagram

## Design Highlights
- 10 entities: Restaurant, MenuItem, Customer, Address, Order, OrderItem (weak), Rider, Payment, Rating, PromoCode
- OrderItem is a weak entity (identifying relationship with Order) and resolves the Order-MenuItem
- Rider-Rider is a unary relationship with role names
- No foreign keys inside entities

## Tool
draw.io
