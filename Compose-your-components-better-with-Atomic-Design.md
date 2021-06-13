## Compose and design your components with better with Atomic Design

When you are building an application with a frontend framework it is advised that you create components that can be reused in different parts of an application. For example the key feature of React, a frontend framework, is the composition of components. This means that you should combine different components to create a larger component. A methodology that resonates with this is Atomic Design. I got introduced to Atomic Design during the final project of the minor Web Development & Design. During this project I realized how useful Atomic Design can be and how effective it is to compose components to build bigger components. In this article I will give you a brief introduction to Atomic Design and how I used it in practice. 

### What is Atomic Design?

Components in a User Interface are made up of smaller components, Atomic Design provides a methodology you can follow for creating components.
Atomic Design is an methodology for creating user interfaces created by Brad Frost.
The basic gist of Atomic Design is to break down interfaces into fundamental building blocks and work from there. In Atomic Design there are five distinct levels you should follow:

1. Atoms
2. Molecules
3. Organisms
4. Templates
5. Pages

### The five levels of Atomic Design in practice

**Atoms**

Atoms are the most basic components in an interface. Examples of Atom components would be generic elements like: buttons, links, etc. These sort of components don't do much on their own but they are reused a lot in an application and are generally used in other components

An example of an Atom component would be this input component we use in the final project for our minor:

```svelte
<input on:change {value} {name} {type} {...$$restProps} />
```

**Molecules**

In chemistry when you combine atoms together you get molecules, this same principle is applied in Atomic design. Molecule components are made up of different Atom components. In the following example the input component is used to create a input component with a label.

```svelte
<label for={id}>
	<slot />
	<Input on:change value={initialValue} {name} {type} {...$$restProps} />
</label>
```

**Organisms**

Molecule components give you some building blocks to work with. Now these components can be combined together to create a more complex Organism component. Organisms are components that form a relatively complex, distinct section of an interface. Take for example this navigation menu we created in our project:

```svelte
<nav>
	<ul>
		<li><NavItem><ChatIcon {fill} /></NavItem></li>
		<li><NavItem><LetterIcon {fill} /></NavItem></li>
		<li><NavItem><ProfileIcon {fill} /></NavItem></li>
	</ul>
</nav>
```

**Templates**

At the template stage different organisms are combined and the interface of application starts to come together. Templates are a way to ensure that your layouts stay consistent. An example of a template would be this Chat Template we created in our project:

```svelte
<main>
	{#each messages as message (message.id)}
		{#if message.sender.id === userId}
			<audio controls src={message.file} type="audio/ogg" class="you" />
		{:else}
			<audio controls src={message.file} type="audio/ogg" />
		{/if}
	{/each}
</main>
<footer>
	{#if userRole === 'user'}
		<SpokenText
			--align="center"
			text="Klik op de microfoon en stel nog een vraag of bedank de vrijwilliger"
			{medium}
		/>
	{/if}
	<AudioRecorder />
</footer>
```

**Pages**

Finally, pages are the final piece of a puzzle and each one will implement a specific template. Pages are when the interface finally comes together and these are the interfaces that a user will see in an application. For example, in this instance the Chat template is combined with the Header template to create the page

```svelte

<Header>
	<Back slot="left" href="/dashboard" />
	<SpokenText --align="center" slot="middle" text="Gesproken bericht" />
	<Help slot="right" />
</Header>
<main>
	{#each messages as message (message.id)}
		{#if message.sender.id === userId}
			<audio controls src={message.file} type="audio/ogg" class="you" />
		{:else}
			<audio controls src={message.file} type="audio/ogg" />
		{/if}
	{/each}
</main>
<footer>
	{#if userRole === 'user'}
		<SpokenText
			--align="center"
			text="Klik op de microfoon en stel nog een vraag of bedank de vrijwilliger"
			{medium}
		/>
	{/if}
	<AudioRecorder />
</footer>
```

### Conclusion

Atomic Design is a really useful methodology to follow when working with a frontend framework. It provides a way of creating a library of components that can be used anywhere in the application to create pages. This is especially convenient when you are collaborating with different developers in a project because it brings a structured and organized workflow to making user interfaces.


#### Sources

I used the following sources to write this article:

- [Atomic Design - Brad Frost](https://bradfrost.com/blog/post/atomic-web-design/)
- [Atomic Design for Developers: Better Component Composition and Organization](https://dev.to/benjaminwfox/atomic-design-for-developers-better-component-composition-and-organization-2n3l)



