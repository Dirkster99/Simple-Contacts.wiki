Welcome to the Simple-Contacts wiki!

Adding categories into VCard:

https://github.com/mangstadt/ez-vcard/blob/53d15f4ee373cf72b0ccd9a289c8395f3951dbb6/src/main/java/ezvcard/property/Categories.java
`VCard vcard = new VCard();`

`Categories categories = new Categories();`
`categories.getValues().add("Developer");`
`categories.getValues().add("Java coder");`
`categories.getValues().add("Ladies' man");`
`vcard.setCategories(categories);`