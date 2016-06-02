Here are a few FIX messages

Remember the following relevant FIX message is :

1) the following relevant FIX message according to message type (tag 35) if it exists

2) else the following relevant FIX message is the first one which is related to the same symbol (tag 55)

3) else none FIX message is relevant



blablabla8=FIX...|35=V|55=EURUSD|262=00003|10=000|3.1416

8=FIX...|35=D|55=EURUSD|37=EURUSD#000001|10=000|

[2016-06-01 01:14]8=FIX...|35=W|55=EURUSD|262=00003|3=first|10=000|

8=FIX...|35=W|55=EURUSD|262=00003|3=second|10=000|

what a nice FIX log file !

bla8=FIX...|35=V|55=EURUSD|262=00004|10=000|useless text

8=FIX...|35=D|55=EURUSD|37=EURUSD#000002|10=000|

8=FIX...|35=W|262=00004|10=000|

8=FIX...|35=8|55=EURUSD|37=EURUSD#000002|10=000|

blabla



