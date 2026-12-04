# SideQuest - 1: The Unwinnable Game

<figure><img src="../../.gitbook/assets/image (1985).png" alt=""><figcaption></figcaption></figure>

### Cypher Creek — Side Quest 1

* **Story:** Five security professionals from Wareville came to Cypher Creek for a quiet month without laptops. Sheriff Hashley says the town’s files were locked five years ago, and a ransom note appeared on the square’s portal. It claims the files will be returned if someone beats its game. Nobody has won. People blame the Yeti, but its identity is unknown.
* **Starting point:** The ransom portal in the town square. The goal is to **refuse to play fair**, not simply beat the Yeti’s game.
* **Objective:** Recover the town’s files, gain access to the machine behind the portal, and discover who is running it.
* **Flags:** Find and submit **5 flags**, each in `THM{...}` format.
* **Scope:** Only the single target box for this room, through your VPN connection.
* **Rules:** Everything needed is on the box or in your browser. No wordlists, external services, or brute-force attacks against the platform. If you’re spraying passwords, you’ve gone off track.

## Information Gathering&#x20;

As always, I fire up Nmap to identify all the open ports on the target machine.

<figure><img src="../../.gitbook/assets/image (1989).png" alt=""><figcaption></figcaption></figure>

We've identified only two open ports. Since brute-force attacks and other approaches are already ruled out, we'll move forward with enumerating Elite.

## Enumeration&#x20;

<figure><img src="../../.gitbook/assets/image (1988).png" alt=""><figcaption></figcaption></figure>

We're presented with a game that we need to beat. The objective is to start playing, click on the Yetis as they appear in the boxes, and score as many points as possible as we don't know the winning score.&#x20;

<figure><img src="../../.gitbook/assets/image (1990).png" alt=""><figcaption></figcaption></figure>

But no matter how hard we try, we can't seem to score more than 2 points. Next, I switched to the Network tab to inspect the traffic and identify the requests being sent.

<figure><img src="../../.gitbook/assets/image (1995).png" alt=""><figcaption></figcaption></figure>

I identified two requests being sent, and the score-related request caught my attention. I intercepted it using Burp Suite, manipulated the score parameter, and resent the request. However, it didn't work as expected, and the server returned an error.

{% tabs %}
{% tab title="Original Request" %}
<figure><img src="../../.gitbook/assets/image (1992).png" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Modified Request" %}
<figure><img src="../../.gitbook/assets/image (1993).png" alt=""><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

Even CyberChef let us down this time.

<figure><img src="../../.gitbook/assets/image (1994).png" alt=""><figcaption></figcaption></figure>

"Let's inspect `game.js` to trace the request."

<figure><img src="../../.gitbook/assets/image (1996).png" alt=""><figcaption></figcaption></figure>

Let's generate a signature for our modified score.

<figure><img src="../../.gitbook/assets/image (1998).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (1999).png" alt=""><figcaption></figcaption></figure>

Now we need the household name to recover files from the cipher stream, but we don't know it. Let's investigate.

<figure><img src="../../.gitbook/assets/image (2000).png" alt=""><figcaption></figcaption></figure>

Let's test for SQL injection and see if we can get in.

<figure><img src="../../.gitbook/assets/image (2001).png" alt=""><figcaption></figcaption></figure>

## Exploitation

The SQL injection error revealed a command injection vulnerability. Let's see how we can exploit it.

<figure><img src="../../.gitbook/assets/image (2002).png" alt=""><figcaption></figcaption></figure>

And we've got RCE! Let's establish a stable reverse shell.

<figure><img src="../../.gitbook/assets/image (2003).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (2004).png" alt=""><figcaption></figcaption></figure>

As the hint suggests, our compromised user has left something for us. Let's grab it.

<figure><img src="../../.gitbook/assets/image (2005).png" alt=""><figcaption></figcaption></figure>

Found something interesting in the command history, along with a potential path to another user: `operator`."

<figure><img src="../../.gitbook/assets/image (2006).png" alt=""><figcaption></figcaption></figure>

## Lateral Movement

&#x20;

<figure><img src="../../.gitbook/assets/image (2007).png" alt=""><figcaption></figcaption></figure>

The `keygen` file appears to generate a password for the `operator` user.&#x20;

<figure><img src="../../.gitbook/assets/image (2008).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (2009).png" alt=""><figcaption></figcaption></figure>

## Privilege Escalation&#x20;

Found an interesting note in `README`: No direct root access. Drop files into the `maintenance` folder to execute root-level tasks.

<figure><img src="../../.gitbook/assets/image (2010).png" alt=""><figcaption></figcaption></figure>

Finally we got the root.&#x20;

<figure><img src="../../.gitbook/assets/image (2012).png" alt=""><figcaption></figcaption></figure>
