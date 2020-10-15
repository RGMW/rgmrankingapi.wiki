## rgmrankingapi documentation




## **promote**

**Arguments:**

- Key (String)
- userId (number)

**Returns:**

(Promise)

- status (String) 
- group (Number)
- username (String)
- userid (Number)
- oldrank (String)
- newrank (String)
__ __
## **demote**

**Arguments:**

- Key (String)
- userId (number)

**Returns:**

(Promise)

- status (String) 
- group (Number)
- username (String)
- userid (Number)
- oldrank (String)
- newrank (String)
__ __
## **setRank**

**Arguments:**

- Key (String)
- userId (number)
- rankId (number)

**Returns:**

(Promise)

- status (String) 
- group (Number)
- username (String)
- userid (Number)
- oldrank (String)
- newrank (String)
__ __
## **shout**

**Arguments:**

- Key (String)
- message (String)

**Returns:**

(Promise)

- status (String) 
- group (Number)
- message (String)
__ __
## **joinrequest**

**Arguments:**

- Key (string)
- userId (number)
- accept (boolean)

**Returns:**

(Promise)

- status (String) 
- group (Number)
- username (String)
- userid (Number)
- action (String)
