# SingletonBehaviour
Utils/Singleton/SingletonBehaviour.cs

## Dependencies
There are no dependencies.

## Usage
### Making a singleton
    public class SimpleLogger : HappyTools.SingletonBehaviour<SimpleLogger>
    {
        [SerializeField] string message;
        public void LogMessage(string speaker)
        { 
            Debug.Log(speaker + " : " + message);
        }
    }
### Referencing it
    SimpleLogger.Instance.LogMessage("Me");

## Description
`SingletonBehaviour` adds singleton-like functionality to a `Monobehaviour`.

`SingletonBehaviour` subclasses `Monobehaviour`.  
When you derive a class from `SingletonBehviour`, you must pass the class as the template argument T.

It checks if an instance is initialized at `Awake()`.  
If there is an instance, it will destroy it and register itself.

If you reference the `Instance` property when there is no instance of it in the scene, it causes an error and returns null.

## See also
-