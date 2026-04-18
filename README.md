# Demographic-Data-Analyzer

import pandas as pd

def calculate_demographic_data(print_data=True):
    df = pd.read_csv('adult.data.csv')

    # 1. Race count
    race_count = df['race'].value_counts()

    # 2. Average age of men
    average_age_men = round(df[df['sex'] == 'Male']['age'].mean(), 1)

    # 3. Percentage with Bachelor's degree
    percentage_bachelors = round((df['education'] == 'Bachelors').mean() * 100, 1)

    # 4-5. Advanced education = Bachelors, Masters, Doctorate
    advanced_edu = df['education'].isin(['Bachelors', 'Masters', 'Doctorate'])
    higher_salary = df['salary'] == '>50K'

    percentage_bachelors_rich    = round(( higher_salary &  advanced_edu).sum() /  advanced_edu.sum() * 100, 1)
    percentage_non_bachelors_rich = round((higher_salary & ~advanced_edu).sum() / (~advanced_edu).sum() * 100, 1)

    # Aliases expected by the tests
    higher_education_rich = percentage_bachelors_rich
    lower_education_rich  = percentage_non_bachelors_rich

    # 6. Min hours per week
    min_work_hours = df['hours-per-week'].min()

    # 7. % of min-hour workers earning >50K
    min_workers = df[df['hours-per-week'] == min_work_hours]
    rich_percentage = round((min_workers['salary'] == '>50K').mean() * 100, 1)

    # 8. Country with highest % earning >50K
    country_stats = (
        df[df['salary'] == '>50K']['native-country'].value_counts() /
        df['native-country'].value_counts() * 100
    )
    highest_earning_country = country_stats.idxmax()
    highest_earning_country_percentage = round(country_stats.max(), 1)

    # 9. Most popular occupation for >50K earners in India
    top_IN_occupation = (
        df[(df['native-country'] == 'India') & (df['salary'] == '>50K')]
        ['occupation'].value_counts().idxmax()
    )

    if print_data:
        print("Number of each race:\n", race_count)
        print("Average age of men:", average_age_men)
        print(f"Percentage with Bachelors degrees: {percentage_bachelors}%")
        print(f"Percentage with higher education that earn >50K: {higher_education_rich}%")
        print(f"Percentage without higher education that earn >50K: {lower_education_rich}%")
        print(f"Min work time: {min_work_hours} hours/week")
        print(f"Percentage of rich among those who work fewest hours: {rich_percentage}%")
        print("Country with highest percentage of rich:", highest_earning_country)
        print(f"Highest percentage of rich people in country: {highest_earning_country_percentage}%")
        print("Top occupations in India:", top_IN_occupation)

    return {
        'race_count':                          race_count,
        'average_age_men':                     average_age_men,
        'percentage_bachelors':                percentage_bachelors,
        'higher_education_rich':               higher_education_rich,
        'lower_education_rich':                lower_education_rich,
        'min_work_hours':                      min_work_hours,
        'rich_percentage':                     rich_percentage,
        'highest_earning_country':             highest_earning_country,
        'highest_earning_country_percentage':  highest_earning_country_percentage,
        'top_IN_occupation':                   top_IN_occupation,
    }
