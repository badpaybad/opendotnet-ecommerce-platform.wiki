# Overview code structure:
https://docs.google.com/drawings/d/1hCTsRadUU9OF4uUHZ7ovPPuJ1szzQTYRDi9p_OVla6E/edit?usp=sharing

# Developer just need to implement CommandHandle, AggregateRoot, EventHandle
Create new project in solution, add reference DomainDrivenDesign.Core


## Inherit AggregateRoot (Domain business)
Code sample: https://github.com/badpaybad/opendotnet-ecommerce-platform/blob/master/DomainDrivenDesign.CoreEcommerce/DomainShoppingCart.cs


## ICommandHandle
Code sample: https://github.com/badpaybad/opendotnet-ecommerce-platform/blob/master/DomainDrivenDesign.CoreEcommerce/Commands/ShoppingCartCommandHandles.cs


## IEventHandle
Code sample: https://github.com/badpaybad/opendotnet-ecommerce-platform/blob/master/DomainDrivenDesign.CoreEcommerce/Events/ShoppingCartEventHandles.cs


## dll build from this project will auto load by DomainDrivenDesign.Core.Implements.MemoryMessageBuss.AutoRegister()
Must add reference this project to prject web frontend (api) eg: Core.FrontEnd


# UI usage
Your commands declare for ICommandHanlde, push command to memory buss 
  MemoryMessageBuss.PushCommand(new CreateShoppingCart(cartId, currentUserId, LanguageId, CurrentIpAddress, SiteDomainUrl));

## Command sender: Currently use in-memory, simply dictionary to dispatch type of commands and events. You can rewrite inside function PushCommand and class EngineeCommandWorkerQueue to connect to AWS or Reis queue, Azure bus, RabitMq 

