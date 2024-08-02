## The `Broadcaster` class is a core component of the library. It manages multiple mailers, providing functionality to create and control mailers.

### Initialization
```python
from aiogram_broadcaster import Broadcaster

broadcaster = Broadcaster(bot1, bot2, bot3, storage=..., additional_context="some_value")
broadcaster.setup(dispatcher)  # Setup the context, and startup, shutdown events
```


### Attributes

* #### bots (Tuple[bot, ...]): List of bots used to restore mailers.
* #### storage (Optional[[BaseStorage](https://github.com/loRes228/aiogram_broadcaster/tree/dev/aiogram_broadcaster/storages)]): Storage of mailers.
* #### context (Dict[str, Any]): Context for Dependency injection, used in events, placeholders, intervals and some contents.
* #### event ([Event](https://github.com/loRes228/aiogram_broadcaster/blob/dev/aiogram_broadcaster/event/event.py)): Root event instance for bind other events.
* #### placeholder ([Placeholder](https://github.com/loRes228/aiogram_broadcaster/blob/dev/aiogram_broadcaster/placeholder/placeholder.py)): Root placeholder instance for bind other placeholders.
* #### mailers (Dict[int, [Mailer](https://github.com/loRes228/aiogram_broadcaster/blob/dev/aiogram_broadcaster/mailer/mailer.py)]): Mapping of the all mailers.

### Methods
* #### get_mailers(magic: Optional[MagicFilter] = None) -> MailerGroup:
