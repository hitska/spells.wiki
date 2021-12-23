Спеллы для [куклоскрипта](https://wagonofdoubt.github.io/Dollchan-Extension-Tools/ru/).

### Заменяет всех чмононимов на кукарекающих петухов

`!#exph[soc](/post__trip/) &`
`(#name(Аноним) | #name(Питух))`

`#rep[soc](/<span class="post__anon">Аноним<\/span>\s*<span class="post__time">([\s\S]*?)<article id="([\S]*?)" class="([\s\S]*?)">([\s\S]*?)<\/article>/mg,<span class="post__anon">Питух</span><span class="post__time"><article id="" class=""><a href="https://youtu.be/WkUmIFIsY8k" target="_blank" rel="nofollow noopener noreferrer" class="de-video-link de-ytube">https://youtu.be/WkUmIFIsY8k</a><span href="#" class="media-expand-button">[РАСКРЫТЬ]</span></article>)`

`#rep[soc](/<a href="mailto:sage" class="post__email">Аноним<\/a>\s*<span class="post__time">([\s\S]*?)<article id="([\S]*?)" class="([\s\S]*?)">([\s\S]*?)<\/article>/mg,<a href="mailto:sage" class="post__email">Питух</a><span class="post__time"><article id="" class=""><a href="https://youtu.be/WkUmIFIsY8k" target="_blank" rel="nofollow noopener noreferrer" class="de-video-link de-ytube">https://youtu.be/WkUmIFIsY8k</a><span href="#" class="media-expand-button">[РАСКРЫТЬ]</span></article>)`