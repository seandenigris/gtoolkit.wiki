## Extending the Inspector

Add the `<gtInspectorPresentationOrder: {{aNumber}}>` annotation to:
1. A keyword message accepting aComposite as its argument and building a presentation on it. For example:
```smalltalk
gtInspectorMagritteIn: composite
	<gtInspectorPresentationOrder: 40>
	composite magritte
		title: 'Form';
		display: [ self ];
		when: [ self magritteDescription isContainer not or: [ self magritteDescription notEmpty ] ]
```
2. A unary method returning an object which responds to `#`, returning a block equivalent to the method in #1 above. For example, this is used in Magritte description getters, by setting `#glmPresentation:` like this:
```smalltalk
descriptionContents
	<gtInspectorPresentationOrder: 2>

	^ MAMemoDescription new
			label: 'Contents';
			accessor: #asString;
			glmPresentation: [ :a | a pharoScript ];
			yourself
```