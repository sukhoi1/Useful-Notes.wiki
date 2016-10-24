How to get index using LINQ?

http://stackoverflow.com/questions/2471588/how-to-get-index-using-linq

myCars.Select((car, index) => new {car, index}).First(myCondition).index;