<!-- Shared contact form (People > Join us, Contact). Formspree form: https://formspree.io/f/xrpkoloo. -->
```{=html}
<form class="contact-form" action="https://formspree.io/f/xrpkoloo" method="POST">
<div class="row-2">
<label>Name<input type="text" name="name" required autocomplete="name"></label>
<label>Email<input type="email" name="email" required autocomplete="email"></label>
</div>
<label>Reason
<select name="reason" required>
<option value="Join the lab">Join the lab</option>
<option value="Collaboration">Collaboration</option>
<option value="Media">Media</option>
<option value="Other">Other</option>
</select>
</label>
<label>Message<textarea name="message" rows="6" required></textarea></label>
<input type="text" name="_gotcha" class="hp" tabindex="-1" autocomplete="off" aria-hidden="true">
<input type="hidden" name="_subject" value="FLECO Lab website: new message">
<p class="privacy">By sending this form, you consent to Andrea Duane processing your name, email, the reason for your message and the message itself to reply to you. Messages are delivered through Formspree, a service based in the United States. You can withdraw your consent or ask to see or delete your data at any time. More information: <a href="legal.html">Legal notice and privacy</a>.</p>
<button type="submit">Send</button>
</form>
```
