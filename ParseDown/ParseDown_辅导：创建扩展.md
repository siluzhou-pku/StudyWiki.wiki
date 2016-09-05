### 禁用元素

这个例子禁用头部元素，这意味着  Atx Header和 Setext Header元素都会被禁用.


``` php
class Extension extends Parsedown
{
    protected function blockHeader($Line)
    {
        return;
    }

    protected function blockSetextHeader($Line)
    {
        return;
    }
}
```

你可以这样子操纵其他元素类型，包括行内元素类型，例如，禁用图像类型你可以继承 `inlineImage`.


注意，禁用所有header元素，你也应该禁用 HTML支持.你可以把 `MarkupEscaped`选项设置为 `true`来修改.

### 更改元素标注


元素
本实例添加图片元素“源”的基本路径


``` php
class Extension extends Parsedown
{
    private $baseImagePath = 'http://cdn.example.com/';

    protected function inlineImage($Excerpt)
    {
        $Image = parent::inlineImage($Excerpt);

        $Image['element']['attributes']['src'] = $this->baseImagePath . $Image['element']['attributes']['src'];

        return $Image;
    }
}
```

你可以用同样的方法设置其他元素.

### 添加行内元素

这个例子添加了一个 ColoredText元素. 你可以在 github.com/erusev/parsedown/issues/262 看到这个元素的秒速. 

``` php
class Extension extends Parsedown
{
    function __construct()
    {
        $this->InlineTypes['{'] []= 'ColoredText';

        $this->inlineMarkerList .= '{';
    }

    protected function inlineColoredText($Excerpt)
    {
        if (preg_match('/^{c:([#\w]\w+)}(.*?){\/c}/', $Excerpt['text'], $matches))
        {
            return array(
                'extent' => strlen($matches[0]),
                'element' => array(
                    'name' => 'span',
                    'text' => $matches[2],
                    'attributes' => array(
                        'style' => 'color: '.$matches[1],
                    ),
                ),
            );
        }
    }
}
```

你也可以用这种方法处理其他元素.

### 添加多行元素

这个例子在多行内添加粗体扩展


``` php
class Extension extends Parsedown
{
```

这个数组下标是需要匹配的模式的第一个字符，第二个数组是当发现这个字符的时候需要调用的函数， 省略函数名称的块和行内元素.
``` php

    function __construct()
    {
        $this->BlockTypes['*'] []= 'BoldText'; 
    }

    protected function blockBoldText($Line,$Block)
    {
        if (preg_match('/^\*\*/', $Line['text'], $matches))
        {
            return array(
                'char' => $Line['text'][0],
                'element' => array(
                    'name' => 'strong',
                ),
                'text' => ''
            );
        }
    } 

```

Adding the continue to the end of the function will cause this function to be caused on the next line after the start of the block and every proceeding line until 
``` php
    protected function blockBoldTextContinue($Line,$Block)
    {
        if (isset($Block['complete']))
        {
            return;
        }
        // A blank newline has occurred
        if (isset($Block['interrupted']))
        {
            $Block['element']['text'] .= "\n";
            unset($Block['interrupted']);
        }
        //Check for end of the block. 
        if (preg_match('/\*\*/', $Line['text']))
        {
            $Block['element']['text'] = substr($Block['element']['text'], 1);
```
这将会标记为已完成块，继续函数不会被再次调用

```php
            $Block['complete'] = true;
            return $Block;
        }
        
        $Block['element']['text'] .= "\n".$Line['body'];
        
        return $Block;
    }
}
```
在函数名称后面添加Complete，当一个语块标记为完成块的时候会调用这个函数。


```php

    protected function blockBoldTextComplete($block)
    {
        return $block;
    }

```