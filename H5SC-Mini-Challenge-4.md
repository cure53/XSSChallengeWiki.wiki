# H5SC Mini-Challenge 4

This challenge was public for a few hours on 1st of April 2016. It involved Flash, `ExternalInterface`, one obvious - and another less obvious solution.

## Source Code

```actionscript
{
    import flash.display.Sprite;
    import flash.external.ExternalInterface;
    import flash.text.TextField;
    
    public class Main extends Sprite
    {
        public function Main() 
        {
            ExternalInterface.call('console.dir', loaderInfo.parameters);
            var text:TextField = new TextField();
            text.height = 200;
            text.width = 600;
            text.text = "Can you XSS me? Execute an alert(1) and win fame and glory :)\r\nSend a mail to mario@cure53.de once you did it.";
            text.text += loaderInfo.parameters.text?loaderInfo.parameters.text:"";
            addChild(text);
        }
    }
}
```

## The obvious solution

TBD

## The not so obvious solution

TBD