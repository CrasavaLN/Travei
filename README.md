# Travei
https://www.figma.com/slides/nmjq7MATJdjJOdPywhF1RV/Travel?node-id=8-140&t=inZTDTUDJ270lkzP-0Travel
import requests
from bs4 import BeautifulSoup
import re

def extract_keywords(text):
    """Извлекает ключевые слова "персонал" и "завтрак" из текста."""
    keywords = []
    if re.search(r'\bперсонал\b', text, re.IGNORECASE):
        keywords.append("персонал")
    if re.search(r'\bзавтрак\b', text, re.IGNORECASE):
        keywords.append("завтрак")
    return keywords

def get_reviews_from_url(url):
    """Получает отзывы с указанного URL и возвращает словарь {номер: текст_отзыва}."""
    try:
        response = requests.get(url)
        response.raise_for_status()
        soup = BeautifulSoup(response.content, 'html.parser')
        reviews = {}

        review_blocks = soup.find_all('div', class_='review-item')

        for i, review_block in enumerate(review_blocks): # Добавляем нумерацию отзывов
            review_text_element = review_block.find('p', class_='review-text')

            if review_text_element:
                review_text = review_text_element.text.strip()
                # Преобразуем номер в буквенный вид (a, b, c, ...)
                letter_index = chr(ord('a') + i)  # chr(ord('a') + 0) = 'a', chr(ord('a') + 1) = 'b', и т.д.
                reviews[letter_index] = review_text
            else:
                print(f"Предупреждение: Не удалось найти текст отзыва в блоке {i+1}.  Пропускаем.")

        return reviews

    except requests.exceptions.RequestException as e:
        print(f"Ошибка при запросе к URL: {e}")
        return None
    except Exception as e:
        print(f"Ошибка при парсинге HTML: {e}")
        return None

def analyze_reviews(reviews):
    """Анализирует отзывы, извлекает ключевые слова и сортирует по количеству ключевых слов."""
    review_data = []
    for number, review_text in reviews.items():
        keywords = extract_keywords(review_text)
        review_data.append({"number": number, "text": review_text, "keywords": keywords, "keyword_count": len(keywords)})

    # Сортируем по убыванию количества ключевых слов
    sorted_reviews = sorted(review_data, key=lambda x: x["keyword_count"], reverse=True)
    return sorted_reviews


def main():
    url = "https://www.hotels.ru/reviews/russia/ufa"
    reviews = get_reviews_from_url(url)

    if reviews:
        analyzed_reviews = analyze_reviews(reviews)

        print("Отзывы, отсортированные по количеству ключевых слов (персонал, завтрак):")
        for review in analyzed_reviews:
            print(f"Номер отзыва: {review['number']}")
            print(f"Текст отзыва: {review['text']}")
            print(f"Ключевые слова: {review['keywords']}")
            print(f"Количество ключевых слов: {review['keyword_count']}")
            print("-" * 20)
