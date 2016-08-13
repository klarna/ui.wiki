A custom `className` to be added to the component is the simplest way of adding styles to a component. To support this feature:

1. Add a `className` prop to your component:
  
  ```javascript
  YourComponent.propTypes = {
    className: PropTypes.string
  }
  ```

2. Get it from the props in the render:
  
  ```javascript
  function YourComponents (props) {
    const { className } = props
  ```

3. When setting up the classes of the outermost component, add the `className` as the last:
  
  ```javascript
  return (
    <div className={classNames('yourcomponent', 'big', className)}>
     {/* ... */}
    </div>
  )
  ```