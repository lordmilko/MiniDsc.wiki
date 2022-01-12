Terraform is great! There are a few problems however

* As soon as you you require functionality that isn't supported by a vendor's given provider yet, pretty much your only option is to roll your own custom script that implements the same functionality
* Such scripts don't exactly integrate well with the main Terraform configuration; passing all of this configuration state to all your custom scripts is clunky and messy; redeclaring the configuration values for Terraform and your scripts separately only complicates things further
* As of writing, the only language that is supported for writing custom Terraform providers is **Go**. Do you know Go? I don't. I'm sure Go is great, but the thing is I'm not here to learn Go, or even how to write a custom Terraform provider for that matter - I came here to write some infrastructure as code!
* Even if you choose to proceed anyway you're still probably screwed; who's to say your vendor has an API library that is compatible with Go, or if they do, implements the functionality you require? You can do practically anything with VMware using the PowerCLI PowerShell library. The same isn't true for *govmomi*, VMware's Go library for the vSphere API. I've encountered a number of situations where VMware's *govmomi* library simply didn't implement functionality that *was* present in PowerCLI
* Configuration is done as a "flat list". This makes it difficult to see the relationship between various components

But what about PowerShell DSC? DSC is PowerShell - everybody loves PowerShell, right? Except:

* DSC is **not** PowerShell. DSC is a domain specific language that just so happens to be implemented in the PowerShell *engine*. Unlike regular PowerShell, DSC markup documents are evaluated at *parse* time, rather than *dynamically* at *runtime*. As a result, any funky tricks you try and do to reduce the amount of repetition you're doing defining duplicate resources isn't going to work
* Not to worry however, because the recommended way to do this is to actually define the desired configuration separately in a set of hashtables! Then you can easily execute the DSC resource for each element in the configuration. Well that's great, except the entries in this configuration tree are all given anonymous names. What is this random hashtable for, what does it represent? Who knows! The whole thing is just a big unreadable mess
    ```powershell
    # What do these Hashtables represent? Who knows. I sure hope your configuration doesn't get too complicated!
    $MyData =
    @{
        AllNodes =
        @(
            @{
                NodeName = "VM1"
            },

            @{
                NodeName = "VM2"
            }
        )
    }
    ```
* By the way, I hope your DSC module doesn't require any third party resources, because again - DSC documents are evaluated at *parse* time, so your calls to `Install-Module` aren't going to work - if the third party DSC module isn't already installed at the point the script runs, the script will fail to run. So instead of writing a single PowerShell *file* for managing your configuration, you now need two: one to install the resources, another to do the actual configuration. ***Why***?
* And that's before we then deal with all this crazy *.mof file business. No doubt this "configuration manager" design has its purposes for ensuring your systems are constantly kept in their "desired state configuration", but for many purposes this is *way overkill*
* Speaking of which, are you testing the fact your DSC configuration successfully compiles before you try and deploy it to the desired target server? Watch out! If certain WMI classes aren't installed on your computer then certain resources won't even parse at all!
* How many statements does it take to then invoke your DSC configuration once you've finally written it? Answer: more than one. What are all these statements I need to use? Who knows, it's too complicated
* At least you [can easily write your own custom DSC resources in PowerShell](https://docs.microsoft.com/en-us/powershell/scripting/dsc/resources/authoringresourceclass?view=powershell-5.1). It uses PowerShell 5.0 classes! Now while I don't know about using PowerShell classes for DSC specifically, and I don't know about you, but personally my experience with PowerShell classes is they are a buggy abomination, or at least the PowerShell ISE's handling of them is. Furthermore, not only is there a tonne of overhead, you also have to define a module manifest(!?) This shouldn't be that complicated!
* Like Terraform configuration is also done as a "flat list", making it difficult to see the relationship between various components

I want a way of describing my desired configuration in the way that _I_ want, with as minimal overhead as possible. I don't want to waste any time fighting the configuration *system*, I just want to get down to business. While Terraform and PowerShell are good at what they're made for (managing cloud resources (Terraform) and Windows Server configuration state (DSC) respectively), I feel it's way too easy to run into roadblocks, landing you in unsupported territory. MiniDsc aims to fill that gap. Will it succeed?