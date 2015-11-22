Welcome to the BergDiningApp wiki!

This is the mobile application repo for the project. The server will send this app the menu it needs to display as a JSON string. The app will receive the string, parse it and convert it to a list of objects. It will use this data to populate various views through an adapter class. Below are pages with more details for each topic.

Here is a useful [color pallete](http://www.color-hex.com/color-palette/325)

Here is an [album of mockups](http://imgur.com/a/eMigT)

Here is a really good [material design guideline from Google](https://www.google.com/design/spec/components/grid-lists.html#)

Database Scheme:
DB

TABLE menu

	        COLUMN	

     ROW	DATE	XML


Server -> updated daily

onUpdate()

	pull most recent entry

	parse date

	compare current_date to parsed_date

	if(current_date >= parsed_date+7)

		updateDB();

	else

		exit


updateDB

     connect to dining services

     run html through parser and serializer

     write serialized string to db
endpoint

	pull most recent entry

	serve
