To use the library in it's simplest form you tell it to recognize a CustomerController:

`System.Console.WriteLine(
   ArgumentParser.Build()
     .Recognize(typeof(CustomerController));
     .Parse(args)
     .Invoke());`

Invoke tells the library to execute based on the Parsed input.

If your exe is called "businessapp.exe"
You can invoke the controller below
`public class CustomerController
{
    public void Add(string name)
    {
        System.Console.WriteLine("invoking action Add on customercontroller with name : " + name);
    }
}`
By executing:
businessapp.exe customer add --name "Erik Eriksson"