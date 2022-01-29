## Proposal by myself eheh
treat tees that did not alter their input (except maybe shifting aim) for a certain amout of time as frozen tees. I think that could make a huge difference with the only cost being introducing another layer of uncertainty.
That could even make it viable in ddrace to some degree and I think the threshold can be relatively low.

## Proposal by trml
a nice way to handle it would have been to keep predicting the players, but don't predict the input (when they change too often), but that unfortunately makes players move a bit jittery every time a snapshot correction comes. perhaps there would some way to work around that with some kind of smoothing between snapshots though
(or, maybe not, since zero input would predict gores players as falling down instead of keeping themselves in the air with the hook)

## Proposal by fokkonaut
make g_Config.m_ClAntiPingPlayers accept 0, 1 and 2. if set to 2, the client will only predict players if you hook, hammer, (or any other weapon interactions that can cause player positiong updates) or walk against other players, so that they dont fly around all the time.
See: https://github.com/ddnet/ddnet/issues/1712