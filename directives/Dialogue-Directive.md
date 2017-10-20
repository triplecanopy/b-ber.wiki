# `dialogue` Directive

A `dialogue` directive can be used to create sections with multiple speakers, such as an interview. The markup that is generated wraps the speakers names in `span` elements, and adds HTML classes to their enclosing `p` elements to easily style them.

## Input
```md
::: dialogue:interview-part-one

::Speaker One:: Fusce imperdiet ullamcorper risus, eget tincidunt mi posuere ac. 

::Speaker Two:: Ut tortor urna, consequat a libero eget, tincidunt venenatis dui. 

::One:: Proin tempor suscipit nisi nec faucibus.

::: exit:interview-part-one
```

## Output

```html
<section id="_518200c338ef9dc5d03c23f83ee1c7472dfa84f8" class="dialogue">
    
    <p class="interlocutor-parent"><span class="interlocutor">Speaker One</span> Fusce imperdiet ullamcorper risus, eget tincidunt mi posuere ac.</p>

    <p class="interlocutor-parent"><span class="interlocutor">Speaker Two</span> Ut tortor urna, consequat a libero eget, tincidunt venenatis dui.</p>
    
    <p class="interlocutor-parent"><span class="interlocutor">One</span> Proin tempor suscipit nisi nec faucibus.</p>
</section>
```
