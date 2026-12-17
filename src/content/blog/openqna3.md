---
date: 2026-12-17T12:00:00Z
header_image: '../../images/blog/openqna3/cover.png'
short_description: "Beefy's December Open Q&A looks back on 2026 and discusses security, AI, incentives, liquidity, Stream Finance, community and priorities for 2027."
sub_header: 'Beefy Open Q&A (December 2026)'
title: 'Beefy Open Q&A (December 2026)'
tags: [governance, products]
---

![](../../images/blog/openqna3/cover.png)

Beefy's third Open Q&A of 2026 brought contributors together for a festive end-of-year conversation on the [Beefy Discord Server](https://beefy.finance/discord). Jack, GPMS and Stakius answered community questions, shared their highlights from the year and looked ahead to 2027.

Questions and topics submitted by the community are reproduced below alongside edited answers from the session. The answers have been lightly edited for clarity and length.

## Looking Back

### 1. What were your favourite Beefy moments of 2026?

**Jack:**

> One of the biggest moments for me was seeing our first cross-chain zap work end to end. We had come back from the holidays excited about using Circle's CCTP to let people move from an asset on one chain into a product on another in a single transaction. Until we saw it work, there was a real question about whether bridging would be slow or unreliable. Seeing an asset become USDC, cross chains and go straight into a product made the potential obvious. We spent much of April and May refining cross-chain zaps, then added vault-to-vault zaps. Both were major steps forward for the user experience.
>
> I was also proud of the partnerships and incentive campaigns GPMS helped bring together, and of the contributors and moderators who kept users supported through a difficult year.

**GPMS:**

> A favourite part of the year was seeing partnerships go live after months of work. We worked with Monad and PancakeSwap, ran a Base campaign for Solana tokens, and supported the launch and incentives of tokenized stocks. Closing a deal is a great feeling because it takes a lot of work, and sometimes those conversations do not reach an agreement. It was especially rewarding to see users able to access the products once the campaigns launched.

**Stakius:**

> What stood out to me was how quickly we could connect users with the right help. In a year when people faced real setbacks across crypto, moderators and contributors gave users attention and helped them reach strategists, developers or other support. I'm proud that people who come to Discord can get a more complete response rather than being left to work through a difficult situation alone.

## Security

### 2. [Elon] Is Beefy moving all systems to quantum encryption standards? What happens if ECDSA is broken and Ethereum is no longer secure?

**Jack:**

> We have reviewed our position and the dependencies we rely on. Beefy does not create its own cryptographic standards: we use blockchains and external services, each with their own cryptographic systems. We have been looking at those dependencies to understand whether they have a plan, have already moved, or are making credible progress towards post-quantum standards.
>
> Ethereum has been proactive in discussing its post-quantum roadmap, which gives me confidence that the ecosystem is taking the issue seriously. We will stay alert as standards change, but we are not announcing a dramatic change to Beefy's systems today. Our treasury is held in Safe multisigs; Safe has shared guidance on its own approach, and multisignature custody means compromising one key alone does not necessarily provide access.
>
> If ECDSA were broken, that would be a material threat to funds on blockchains that rely on it, including Ethereum. A cryptographic break does not automatically mean every exposed account can be attacked efficiently, but users should follow authoritative guidance from the relevant ecosystem. Ethereum Foundation researcher Justin Drake has discussed reducing exposure by splitting funds across smaller accounts and, where appropriate, moving funds after use to a fresh address whose public key has not been exposed. We will continue working through our own strategy and monitoring developments; we are not currently making dramatic changes beyond the wider industry's response.

## Integrations and AI

### 3. [CowV1sionist] How can Beefy reverse the TVL slide? What about B2B wallet and app-yield integrations, AI agents and intent routers, or an official Beefy MCP server or agent skill?

**Jack:**

> These ideas have different requirements. We have experience with B2B wallet integrations: Beefy has been available through Base's app experience for close to two years. Wallets and platforms are aggregating more DeFi options, so integrations help keep Beefy distributed and accessible, but simply being listed is not necessarily a lasting competitive advantage unless a platform chooses a sole provider.
>
> We want Beefy to be accessible to AI agents interacting on-chain. We already use internal MCP servers to understand our API endpoints and services, and there is room to expose more through these kinds of tools. We have heard from smaller agent projects seeking integrations, but we are not yet seeing large volumes of activity through AI-led services. Payments such as x402 and agent marketplaces may become more important, but they are not a major focus today.

**Stakius:**

> Wallets are an area I want to explore further next year, including how we can offer yield options within wallets. There are different models: some have a marketplace, while others work with dedicated providers. AI-agent integrations are developing quickly, and I expect we'll keep looking at platforms that can help users find and manage on-chain yield.

## Incentives

### 4. [0x0] Will stock boosts continue in 2027? Will more stocks be added, and are there more Coinbase partnerships coming?

**GPMS:**

> Tokenized stocks were one of our biggest pushes this year, and we want to continue supporting them. We plan to keep discussing incentives for these products on Base and potentially other chains with our partners, especially Coinbase. We are also exploring new types of products and ways to help people use tokenized stocks on Beefy, though those plans depend on our partners as well as us.
>
> The market is still developing. Coinbase recently launched more tokenized ETF products, and if on-chain activity and AI-agent use both grow, I think there is substantial room for tokenized stocks to expand. The outlook for continuing stock incentives in 2027 looks positive, but I can't promise specific campaigns or additions before they are agreed.

## Liquidity and Markets

### 5. [CowV1sionist] Should Beefy address BIFI's liquidity mismatch by building deeper protocol-owned mooBIFI/WETH liquidity and seeking listings on apps?

**Jack:**

> People have different views on how much liquidity BIFI needs. Some focus on the price impact of a large one-off swap, but a buyer making a substantial purchase may choose to spread it across many transactions and adjust the pace to market conditions. I care more about making a typical $10,000 swap attractive and keeping liquidity durable over time than guaranteeing minimal price impact for a $100,000 or million-dollar swap in one shot.
>
> We should keep making BIFI accessible, but I would not advocate putting millions of dollars of protocol funds into liquidity solely to improve very large swaps. Every dollar committed there is a dollar that cannot be used elsewhere. I am relatively comfortable with the current position, while recognizing it can always improve.

**GPMS:**

> From the protocol's perspective, each dollar put into liquidity is a dollar unavailable for another use. I think the current level is reasonable for now.

### 6. [CowV1sionist] What would it take for the team to actively pursue BIFI or mooBIFI listings on lending markets on Base or Ethereum?

**GPMS:**

> We have integrated BIFI and mooBIFI into lending markets before, including isolated markets, but demand was not strong. A lending market needs suppliers and borrowers; if demand is low, the yield for suppliers may need to be subsidized to attract liquidity. We supported that for a time, including a Silo market on Optimism with grant funding, but activity fell when the funding ended.
>
> If demand grows and the economics make sense, we can consider it again. For now, it is not a priority to spend limited funds subsidizing a market without evidence of sustained use.

**Jack:**

> Leveraged borrowing against volatile assets can be risky for users and can create cascading liquidations. Those liquidations may put BIFI into the hands of liquidators who sell into already weak markets. We do not want to encourage excessive leverage that could make a downturn worse for users and the market.

## Stream Finance

### 7. [BitHodler] Is there any news on Stream Finance? How long will court cases delay distribution?

**Jack:**

> We have signed an NDA with Stream's advisors and have had further confidential conversations since our last public update. We can confirm those conversations are happening, but we cannot disclose their confidential content. Stream's advisors are speaking with multiple parties, and users who want to seek more information themselves can reach out to them.
>
> Two legal matters have seen developments. In the McMeans case, involving the original Stream team and the people who acquired and operated Stream at the time of the incidents, proceedings were put on hold while settlement discussions continued. The parties sought a further delay to their planned conference because they are still discussing settlement. That delay does not necessarily mean the case is going nowhere; it may reflect ongoing efforts to resolve it.
>
> The Guanghao case names a wider group, including Stream, curators and lending-market operators, and seeks various claims and damages. Stream is one party among many. Our view is that this case is relevant but does not necessarily prevent Stream from progressing. A bankruptcy process, if one occurs, would also have its own effect on legal actions. We cannot give a timeline for distribution: the process is complicated, expensive and involves many parties. We remain in contact with Stream's advisors and will share what we can when there is a public update.

## Marketing and Community

### 8. [CowV1sionist] Beefy has been quiet on social media and YouTube. Should it focus on viral, high-signal content or dedicate quarterly growth budgets to DeFi creators and TVL referrals?

**Jack:**

> Marketing has faced significant budget cuts. In difficult conditions, the contributor team chose to prioritize building and operating the product safely over travel, events, giveaways, sponsored advertising and co-marketing. We recognize that marketing is not where we want it to be, and it may need renewed energy in 2027.
>
> High-signal content and data visuals could help build attention, but competing in the attention economy takes sustained time and resources. We have previously tried thought leadership and seen some success, but we do not want to become a media business that distracts from improving Beefy's products.
>
> Creator programs and TVL referrals are both worth discussing. We have supported creators before, including with treasury assets and merchandise, and some great videos came out of it. But creator content can have a short shelf life, and it is hard to distinguish signal from noise. Referral systems could be promising, though they take time to build and maintain. We have to weigh those efforts against product development and consider whether the timing and budget make sense.

**GPMS:**

> Marketing is difficult to measure. At events, for example, you can help people see and learn about Beefy, but it is hard to know exactly how many people were reached or what the return was. Our marketing contributors have done a lot with limited resources, and we appreciate their work.

**Stakius:**

> Marketing spend also has to be planned ahead of time. If the market is not receptive when a campaign runs, the budget is spent without the results anyone hoped for. Timing is a real risk, so any growth budget needs to be considered carefully.

### 9. [CowV1sionist] How can the cowmoonity show up better? What does the team need, and could a Cowmoonity Growth Crew use small mooBIFI bounties or merchandise?

**Jack:**

> There is more we can do to involve the community. For years, contributors did a lot of development work behind the scenes, and users often only heard about it at launch. This year, Q&As and more attention to community roles have helped turn that around.
>
> I like the idea of a community growth crew and small rewards for people who contribute. It is something I will take forward as we think about 2027. A program like that needs time to organize, so we need to weigh it against other priorities, but it could help community members support Beefy's growth in a more structured way.

**GPMS:**

> Anyone who feels they can add something positive to Beefy should reach out and share their idea or ask what support they need. Many contributors began as community members. I started in Discord, then moderated and organized events before moving into business development. If there is value to add, the team is open to hearing about it.

**Stakius:**

> The Discord is active, and people can also contact the team through the channels they prefer. Critical feedback is useful when it is constructive. Questions like these make us think about what we could do better, even when they do not come with an easy answer.

## Looking Ahead

### 10. [10101] What is Beefy's roadmap for 2027?

**Jack:**

> Beefy has always been careful about publishing a fixed roadmap. The market changes quickly, and opportunities can appear that no one could have predicted a year earlier. We want to ship products, work with partners and keep improving yield, without locking ourselves into promises that may stop making sense.
>
> A few directions are already clear from this conversation. We want to keep building on cross-chain and vault-to-vault zaps, continue iterating on CLM products and explore ways for the community to contribute more directly. The team is weighing several options for 2027 and expects to settle priorities in the first week of January. Q1 is often a quieter period of focused building; we hope to share more about the direction by late Q1 or Q2.

**GPMS:**

> A fixed annual roadmap is difficult because important opportunities can emerge quickly. Tokenized stocks are a good example: their growth and the partnerships around them developed rapidly. We need to stay ready to act when the market changes.

### 11. What were some of Beefy's major milestones in 2026?

**Jack:**

> We began the year with the MegaETH launch and campaigns with Monad, PancakeSwap and Gearbox. In April, we launched cross-chain zaps, followed by vault-to-vault zaps, extending the ability to move between assets and products across supported chains.
>
> Coinbase incentive campaigns began in the spring, initially focused on bringing Solana assets to Base, and continued through the summer and autumn. In Q3, tokenized stocks became a major focus, and we launched CLMs on Ethereum, adapting the product for the chain's slower block times and MEV environment. We expanded Ethereum CLMs beyond Uniswap to Aerodrome strategies.
>
> Q4 brought a large Aerodrome and Velodrome migration, one-click boosts, a third swap-aggregation partner through Enso, and more Base incentives, including PayPal and Roblox. The year also saw three Open Q&As, and we hope to continue them in 2027.

## Thank you

> Thank you to everyone who made 2026 a great year for Beefy: our users, community members, BIFI holders, partners, infrastructure providers and contributors. Your time, energy and support helped us keep building and operating through a challenging year. We wish you a happy festive season and a good start to 2027.
