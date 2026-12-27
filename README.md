# quick player

**plays a random episode, so lunch doesn't get cold.**

[![the quick player home page](docs/quickplayer.jpg)](https://quickplayer.vercel.app)

### [try it →](https://quickplayer.vercel.app)

## the story

i was having lunch, and i can't eat without watching something. so i opened a streaming app, started searching, and couldn't find anything.

it used to be easier. you switched on the tv, watched whatever was on, and it was usually pretty good.

so i built that. press play and you get something random from a list of about 2,000 youtube videos. don't like it? press next.

there are also channels for comedy, gaming, entertainment, and one that only plays *Taarak Mehta Ka Ooltah Chashmah*.

## run it

```bash
yarn install
yarn dev
```

then open [localhost:3000](http://localhost:3000). built with Next.js, Chakra UI and react-player. the video lists are in `database/`, so making your own channel is just swapping links.

<sub>made in 2022 by [Priyanshu Ratnakar](https://github.com/priyanshuratnakar) and Ahzam Khan.</sub>
