# prompt.ml
16-Level XSS Challenge held in summer 2014 (+1 Hidden Level)


## Rules
* Call `prompt(1)` to win! 
* Run the payload without user interaction
* The payload must renders in at least one of these browsers:

  - Chrome (Latest version)
  - Firefox (Latest version)
  - Internet Explorer 10

* The shorter the payload and better is!




## Level 1
Level 1 is a basic warm-up that requires the user to simply inject active HTML executing `prompt(1)`. The magic is however hidden in the length of the submission. While most browsers allow to execute `prompt(1)` using 24 characters, some do allow for significantly less using an interesting trick on MSIE.

### Code
```
function escape(input) {
    // warm up
    // script should be executed without user interaction
    return '<input type="text" value="' + input + '">';
}
```

### Solutions

```
"><svg/onload=prompt(1)>
```
SVG is always good for a short and crisp attack vector. This one works with **24 characters** and was found by an overwhelming amount of participants.

```
"onresize=prompt(1)>
```
Not too well-known is however, that MSIE, once loaded in IE10 document mode, fires *resize*-events for almost anything in the markup tree. This allows for another shortening, down to **20 characters**.

### Background Info
The *resize*-event is special on MSIE 10 and older - but not on MSIE 11. What makes it special is the fact that it fires for most HTML elements without any user interaction. While useless in most cases, it makes this event particularly interesting for very short XSS vectors as it allows turning attribute-injections into XSS without user interaction. At least on MSIE10 and older.

Info: http://msdn.microsoft.com/en-us/library/ie/ms536959%28v=vs.85%29.aspx

## Level 2

### Code

### Solutions

### Background Info

## Level 3

### Code

### Solutions

### Background Info

## Level 4

### Code

### Solutions

### Background Info

## Level 5

### Code

### Solutions

### Background Info

## Level 6

### Code

### Solutions

### Background Info

## Level 7

### Code

### Solutions

### Background Info

## Level 8

### Code

### Solutions

### Background Info

## Level 9

### Code

### Solutions

### Background Info

## Level 10

### Code

### Solutions

### Background Info

## Level 11

### Code

### Solutions

### Background Info

## Level 12

### Code

### Solutions

### Background Info

## Level 13

### Code

### Solutions

### Background Info

## Level 14

### Code

### Solutions

### Background Info

## Level 15

### Code

### Solutions

### Background Info

## Level 16

### Code

### Solutions

### Background Info

## Hidden Level

### Code

### Solutions

### Background Info