Protector comes with Strong Parameters integration. It makes Strong Parameters be aware of your security scopes: when you assign protected parameters to a restricted entity, Protector automatically permits values that are white-listed. This way security scopes extend to controllers keeping your code DRY and security rules centralised.

## Example

```ruby
class Foo
  protect
    can :create, :foo
    can :update, :bar
  end
end
```

Here's what going to happen at controller level:

---

`foo` is automatically permitted so the following code is not raising any errors:

```ruby
params.inspect # => {:foo => true}
Foo.restrict!(current_user).new(params)
```

---

Protector distracts creation from updating and only permits fields that are really suitable. In the next example, Strong Parameters raise exception since `bar` is not allowed for creation (only for updating):

```
params.inspect # => {:foo => true, :bar => false}
Foo.restrict!(current_user).new(params)
```

---

Automatic permitting can be combined with the manual one. The following code is not raising any exceptions:

```
params.inspect # => {:foo => true, :bar => false}
Foo.restrict!(current_user).new(params.permit(:bar))
```