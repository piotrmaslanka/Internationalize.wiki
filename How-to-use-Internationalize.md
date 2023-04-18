Welcome to the Internationalize wiki!


Internationalize is a way to deal with applications requiring providing mapping of language => keyword by leaving those in a single pre-defined space. This allows for better cooperation with say a translator who doesn't have to track down multiple mappings that you've given and hunt for them across the code-base.

Please review the pydocs for functions [internationalize.get](https://github.com/piotrmaslanka/Internationalize/blob/master/internationalize/provider.py#L17) and [internationalize.get_for](https://github.com/piotrmaslanka/Internationalize/blob/master/internationalize/provider.py#L4) for obtaining them later in code and [internationalize.add_to_kw](https://github.com/piotrmaslanka/Internationalize/blob/master/internationalize/configure.py#L5) and [internationalize.add](https://github.com/piotrmaslanka/Internationalize/blob/master/internationalize/configure.py#24)

I ain't using PyDocs for nothing