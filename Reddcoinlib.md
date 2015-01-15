##Packaging info
#.gitignore
    -python_bitcoinlib.egg-info/
    +dist/
    +.idea/
    +python_reddcoinlib.egg-info/

#setup.py
    -setup(name='python-bitcoinlib',
    -      version='0.3.1-SNAPSHOT',
    -      description='This python library provides an easy interface to the Bitcoin data structures and protocol.',
    -      long_description=README,
    -      classifiers=[
    -          "Programming Language :: Python",
    -      ],
    -      url='https://github.com/petertodd/python-bitcoinlib',
    -      keywords='bitcoin',
    -      packages=find_packages(),
    -      zip_safe=False,
    -      install_requires=requires,
    -      test_suite="bitcoin.tests"
    -     )
    +setup(
    +    name='python-reddcoinlib',
    +    version='0.3.1-SNAPSHOT',
    +    description='This Python library provides an easy interface to the Reddcoin data structures and  protocol.',
    +    long_description=README,
    +
    +    author='Peter Todd, Larry Ren',
    +    author_email='pete@petertodd.org, ren@reddcoin.com',
    +    maintainer='Larry Ren',
    +    maintainer_email='ren@reddcoin.com',
    +    url='https://github.com/reddcoin-project/python-reddcoinlib',
    +    keywords='reddcoin',
    +    package_dir={'reddcoin': 'bitcoin'},
    +    packages=['reddcoin', 'reddcoin.core', 'reddcoin.tests'],
    +    package_data={'reddcoin.tests': ['data/*']},
    +    include_package_data=True,
    +    zip_safe=False,
    +    install_requires=requires,
    +    test_suite='reddcoin.tests',
    +    platforms="All",
    +    classifiers=[
    +        'Environment :: Console',
    +        'Development Status :: 4 - Beta',
    +        'Intended Audience :: Developers',
    +        'License :: OSI Approved :: GNU Lesser General Public License v3 or later (LGPLv3+)',
    +        'Programming Language :: Python :: 2',
    +        'Programming Language :: Python :: 3',
    +        'Operating System :: OS Independent',
    +        'Topic :: Office/Business :: Financial',
    +        'Topic :: Software Development :: Libraries :: Python Modules',
    +    ],
    +)