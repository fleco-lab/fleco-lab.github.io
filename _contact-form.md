<!-- Shared contact form (People > Join us, Contact). Replace FORM_ID with the Formspree form ID (formspree.io/f/FORM_ID). -->
```{=html}
<form class="contact-form" action="https://formspree.io/f/FORM_ID" method="POST">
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
<p class="privacy">The information you send is used only to reply to your message and is not shared with third parties. Messages are delivered through Formspree.</p>
<button type="submit">Send</button>
</form>
```
