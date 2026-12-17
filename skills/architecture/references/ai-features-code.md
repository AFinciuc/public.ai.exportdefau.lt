# Code shapes

TypeScript with zod for the shapes; the same structure holds in any stack (PHP with typed data objects, Python with pydantic). Names are illustrative.

## A schema per component

```ts
import { z } from 'zod'

const Hero = z.object({
  component: z.literal('hero'),
  heading: z.string().max(80),
  body: z.string().max(240).optional(),
  action: z.object({ label: z.string().max(30), href: z.string() }),
})

const Comparison = z.object({
  component: z.literal('comparison'),
  heading: z.string().max(80),
  itemIds: z.array(z.string()).min(2).max(3), // references, not copied values
})

export const Section = z.discriminatedUnion('component', [Hero, Comparison])
export type Section = z.infer<typeof Section>
```

The model returns `Section[]`. Numbers come in as references (`itemIds`) and are read from the database when rendering, so a figure can't drift from its source.

## Rendering

```tsx
export function Sections({ sections }: { sections: Section[] }) {
  return sections.map((section, i) => {
    switch (section.component) {
      case 'hero': return <HeroBlock key={i} {...section} />
      case 'comparison': return <ComparisonBlock key={i} {...section} />
      default: {
        const unhandled: never = section
        throw new Error(`Unknown section ${JSON.stringify(unhandled)}`)
      }
    }
  })
}
```

## Draft and publish

```ts
type Draft = {
  id: string
  pageId: string
  status: 'generating' | 'ready' | 'failed'
  sections: Section[]
  missing: number[] // indexes still to fill after a failure
  runId: string
}

async function publish(user: User, draftId: string) {
  authorize(user, 'page.publish') // a separate permission from editing
  const draft = await drafts.get(draftId)
  if (draft.status !== 'ready') throw new Conflict('Draft is not finished')
  await pages.replaceSections(draft.pageId, draft.sections)
}
```

## Generation as a job

```ts
async function generatePage(job: { draftId: string; userId: string }) {
  const user = await users.get(job.userId)
  const outline = await models.plan.generate({ schema: z.array(z.enum(['hero', 'comparison'])), tools: toolsFor(user) })

  for (const [index, component] of outline.entries()) {
    try {
      const section = await models.fill.generate({ schema: Section, prompt: prompts.section(component), tools: toolsFor(user) })
      await drafts.setSection(job.draftId, index, section)
      broadcast(`draft.${job.draftId}`, { index, section })
    } catch {
      await drafts.markMissing(job.draftId, index)
    }
  }
  await drafts.finish(job.draftId)
}
```

`models.plan` and `models.fill` come from config, so swapping a model (or pointing `fill` at a local one) changes no code.

## Tools that act as the user

```ts
function toolsFor(user: User) {
  return {
    listItems: tool({
      input: z.object({ query: z.string().optional() }),
      run: ({ query }) => items.search(query, { visibleTo: user }), // same policy as the app
    }),
  }
}
```

## The same tools over MCP

```ts
server.tool('list_items', { query: z.string().optional() }, async ({ query }, ctx) => {
  const user = await usersFromToken(ctx.authInfo) // OAuth, one token per named connection
  return items.search(query, { visibleTo: user })
})
```

The app and outside agents share one tool layer; MCP adds authentication and a connection name, nothing else.

## Run records

```ts
type Run = {
  id: string
  promptVersion: string
  model: string
  inputRefs: string[]
  inputTokens: number
  outputTokens: number
  costCents: number
  connection?: string // the name the user gave their agent
}
```
