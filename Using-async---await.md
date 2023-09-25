## Asynchronous Programming in C#

If you're coming to Godot from Unity, you may be used to Unity's coroutine system using `IEnumerator` methods and `yield` statements. Similar functionality in Godot can be achieved using `aysnc` and `await` operators along with methods that return `Task` or `Task<T>`. If you're unfamiliar with these patterns, it may be helpful to refer to some of the following sources:

- ['await' Keyword (Godot)](https://docs.godotengine.org/en/stable/tutorials/scripting/c_sharp/c_sharp_differences.html#doc-c-sharp-differences-await)
- [Task-based asynchronous programming (MSDN)](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-based-asynchronous-programming)
- [How to: Cancel a Task and Its Children (MSDN)](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-cancel-a-task-and-its-children)

### Deferred Operations in Godot

> ⚠️ IMPORTANT
>
> If you try to set values or call functions on a Godot `Control` from outside the main thread, the engine may throw an exception. For this reason, it is better to use `GodotObject`'s built-in `SetDeferred` and `CallDeferred` methods from inside any `async` methods in your code.

Every class that derives from GodotObject has access to the `SetDeferred` and `CallDeferred` methods. `SetDeferred` will set a value at the end of the current frame. `CallDeferred` will call a method during 'idle time,' which is usually the end of the frame.

- [SetDeferred (Godot)](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object-method-set-deferred)
- [CallDeferred (Godot)](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object-method-call-deferred)]

Because these are deferred calls, the values will not be set and the calls will not be made immediately. If you have code after one of these deferred calls that requires the call to occur, you should wait until the next frame to do that work by `await`ing the `ProcessFrame` signal in `SceneTree`.

- [SceneTree - Signals (Godot)](https://docs.godotengine.org/en/stable/classes/class_scenetree.html#signals)

The current `SceneTree` can be accessed by calling `GetSceneTree()` on any object that derives from `Godot.Node`.

Note that there are no deferred 'get' methods. 'Getting' a value from a `Control` does not throw an exception.

> ⚠️ IMPORTANT
>
> Some Godot methods rely on `StringName` parameters to use a 'snake_case' naming convention (used by GDScript) rather than a 'PascalCase' or 'camelCase' convention (used by C#). Because of that, in the case of `SetDeferred` and `CallDeferred` it's best to use the values exposed in `PropertyName` and `MethodName`.

For example:

```cs

var label = new RichTextLabel();

// Don't do this
// This will not work because Godot expects snake_case property and method names
label.CallDeferred("SetText", "Hello World!");
label.SetDeferred("VisibleCharacters", -1);

// Do this instead
label.CallDeferred(RichTextLabel.MethodName.SetText, "Hello World!");
label.SetDeferred(RichTextLabel.PropertyName.VisibleCharacters, -1);

```

### Example Script Using async / await

This script uses a combination of `async` and `await`, `Task` methods, and Godot's `SetDeferred` method to set a `RichTextLabel`'s text and animate it in via a typewriter-style effect. It is a simplified version of what can be found in the `LineView` script included in this plugin.

```cs
[Export]
public RichTextLabel Label { get; set; }

[Export]
public int TypewriterDelayInMilliseconds { get; set; }

public async Task RunLine(LocalizedLine line)
{
	// Use 'CallDeferred' to set the text of the label at the end of the frame.
	Label.CallDeferred(RichTextLabel.MethodName.SetText, line.Text.Text);

	// 'Await' the 'DoTypewriterEffect' task.
	await DoTypewriterEffect();
}

private async Task DoTypewriterEffect()
{
	// Use 'SetDeferred' to set the label's visible character count to 0 at the end of the frame.
	Label.SetDeferred(RichTextLabel.PropertyName.VisibleCharacters, 0);

	// Wait until the next frame.
	// This ensures our deferred calls are processed before we start animating the text.
	await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame);

	// Cache the total number of characters in the label's text.
	// It's important we do this AFTER awaiting the ProcessFrame signal
	// so that we're certain the label is using the values we set via SetDeferred.
	int characterCount = Label.GetTotalCharacterCount();

	for (int i = 0; i < characterCount; i++)
	{
		// Increment Label's visible character count.
		Label.SetDeferred(RichTextLabel.PropertyName.VisibleCharacters, i + 1);

		// Wait for a certain amount of time before continuing.
		await Task.Delay(TypewriterDelayInMilliseconds);
	}

	// Setting VisibleCharacters to -1 ensures all characters are visible.
	Label.SetDeferred(RichTextLabel.PropertyName.VisibleCharacters, -1);
}
```