PropTypes is a built-in feature of React that validates the data in our components to make sure we're instantiating correct data when you use a component. You can specify the JavaScript type for each prop, React element type, use an enum (with oneOf([]) or oneOfType([])), whether it's required, or create a custom validator.

PropTypes also confirm that components only render one parent element.

We can also specify default prop values for the case when props are not passed. Validation would then apply to the default props.