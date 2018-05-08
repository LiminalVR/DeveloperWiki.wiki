Platform App
* Cannot load app bundle locally
 * The path must not have space (we can probably fix it later on)
* Crashing upon unloading experience bundle
  * Failure to deserialize animation curves inside a serializable class on Instantiated objects Below are some found ways to fix the error.
    * Make it private and add the [NonSerialized] attribute on the field
    * Either create a reference to an animation curve elsewhere or put it in a normal class.
