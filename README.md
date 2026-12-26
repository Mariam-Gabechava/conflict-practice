# Conflict Practice
ავტორი: მარიამ გაბეჩავა

## მოგვარებული კონფლიქები

1. **Content და Style Conflict (`index.html` და `style.css`):**
`main` და `feature/discount` ბრენჩებზე ერთდროულად შეიცვალა ფასი „index.html`-ში და ფონის ფერი „style.css`-ში. `git merge feature/discount`-ის დროს წარმოქმნილი კონფლიქტი მოგვარდა VS Code-ში „feature/discount` ბრენჩის ცვლილებების არჩევითი და კონფლიქტის მარკერების სრულად წაშლით.

2.**Modify/Delete Conflict (`promo.html`):**
`main` ბრენჩზე წაიშალა `promo.html`, ხოლო `feature/promo-update` ბრენჩზე განახლდა მისი ტექსტი. `git merge feature/promo-update`-ის დროს წარმოქმნილი კონფლიქტი მოგვარდა ტერმინალიდან `git add promo.html` ბრძანებით, განახლებული ფაილის დატოვების სასარგებლოდ.